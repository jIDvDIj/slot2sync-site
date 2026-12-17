# Autenticação

Esta página descreve o fluxo OAuth2 usando o Google Drive como exemplo, o provedor em
produção hoje. Dropbox e OneDrive passam pelo mesmo mecanismo, só com endpoints, escopo e o
formato de "quem sou eu" próprios de cada um (ver [Provedores de storage](./provedores-de-storage.md)
e [OAuthConfig parametrizado por provedor](#oauthconfig-parametrizado-por-provedor) abaixo). A
pasta local/de rede não usa nada disto: não tem autenticação nenhuma.

## Por que PKCE + escopo restrito ao app

O Slot2Sync é um app instalado (desktop e mobile), incapaz de guardar um client secret de
verdade: qualquer segredo embutido no binário é extraível. A segurança real vem do fluxo
**OAuth2 com PKCE** (RFC 7636): o `code_verifier` nunca trafega na URL de autorização, só o
`code_challenge` (SHA-256). Um `state` aleatório protege contra CSRF. É o padrão da indústria
para apps instalados (mesmo modelo de `rclone`, `gcloud` SDK).

No Google, o escopo pedido é `drive.file` + `openid email`: `drive.file` é **não-sensível**,
o app só enxerga arquivos/pastas que ele mesmo criou, nunca o resto do Drive do usuário, o
que evita o processo de verificação restrita do Google e reduz o risco para quem instala o
app. `openid email` só serve para mostrar a conta conectada na UI. Dropbox e OneDrive seguem
o mesmo princípio com seus próprios mecanismos de restrição (App Folder do Dropbox, pasta
especial `approot` do Microsoft Graph, ambos equivalentes ao `drive.file`, mas resolvidos
pelo **tipo de acesso do app** registrado no console, não por um parâmetro de escopo). Ver
[Decisões técnicas](../decisoes/decisoes-tecnicas.md#escopo-oauth-drivefile).

## Fluxo no desktop: loopback

```
1. Gera code_verifier (aleatório) + code_challenge = BASE64URL(SHA256(verifier))
2. Sobe um listener TCP em 127.0.0.1:porta-efêmera
3. Abre o navegador do sistema na tela de consentimento do Google
4. Usuário autoriza → Google redireciona para 127.0.0.1:porta?code=...&state=...
5. Valida o state (anti-CSRF), extrai o authorization code
6. Troca code + code_verifier por tokens
7. Salva o refresh token no armazenamento de segredos; mantém o access token em memória
```

O listener ignora requisições alheias ao fluxo (ex.: o `favicon.ico` que o navegador pede)
sem encerrar a espera, tem timeout de 5 minutos (o mesmo vale para a espera do deep link no
mobile), e serve páginas HTML simples de
sucesso/erro para o usuário fechar a aba.

O listener aceita redirect em qualquer porta de `127.0.0.1`, então o client do Google é do
tipo **Aplicativo para computador** (Desktop app), que não exige registrar URI de redirect no
console.

Qualquer programa local alcança a porta do loopback, então um pedido com outro `state` é ignorado
e o login continua esperando. No Android, o mesmo vale para deep links de outro login.

Ao sair, o token do Dropbox é revogado. O do Google não é: a revogação derrubaria a autorização
da conta em todos os aparelhos. A Microsoft não oferece esse endpoint.

## Clients nativos, sem intermediário

Cada plataforma usa um client OAuth nativo, e o app fala direto com o token endpoint de cada
provedor. Nenhum servidor intermediário participa do login nem do sync.

O Google exige um `client_secret` no token endpoint do client desktop, mesmo com PKCE. Ele
acompanha o binário e, por definição, não é confidencial: a RFC 8252 e a própria
documentação do Google partem do princípio de que um app distribuído a dispositivos não
guarda segredo. O que protege a troca do authorization code é o PKCE mais a validação do
`state`. No mobile o client do Google não tem secret. Dropbox e Microsoft (OneDrive) aceitam
PKCE puro, com client público e sem secret nas duas plataformas.

## Fluxo no mobile: deep link por custom scheme

O Android não oferece redirect loopback ao navegador, então o redirect volta ao app como
**deep link** de um custom scheme registrado no plugin `deep-link`. Cada provedor tem o seu:

| Provedor | Redirect mobile |
| --- | --- |
| Google | `com.googleusercontent.apps.<prefixo do client ID>:/oauth2redirect`, derivado do client ID em notação de domínio invertida, formato imposto pelo Google |
| Dropbox | `db-<app key>://oauth2redirect` por padrão, sobrescrevível por `SLOT2SYNC_DROPBOX_MOBILE_REDIRECT` |
| OneDrive | `msauth://com.slot2sync.app/<hash da assinatura>`, vindo de `SLOT2SYNC_ONEDRIVE_MOBILE_REDIRECT` (sem ela, só o login mobile do OneDrive falha, com mensagem explícita) |

O client do Google no Android é do tipo **Android**, amarrado ao nome do pacote e ao SHA-1 da
keystore que assina o APK, e precisa ter o esquema de URI personalizado habilitado nas
configurações avançadas do client no Google Cloud Console. O ID vem de
`SLOT2SYNC_GOOGLE_MOBILE_CLIENT_ID`.

O comando de conexão registra o listener de deep link **antes** de abrir o navegador (Custom
Tab), para não perder o redirect se o app já estiver em segundo plano. O listener fica ativo
até chegar o redirect do próprio login: links que não correspondem ao redirect esperado
(comparado por scheme, host, porta e caminho, ignorando a query) são descartados, e o
listener é liberado quando o login termina, falha, expira ou é cancelado.

O scheme do Google não fica no `tauri.conf.json`, porque cada build usa um client diferente
(debug e release têm SHA-1 diferentes). Ele entra no build pela opção `--config` do CLI do
Tauri, e o `build.rs` interrompe o build Android quando `SLOT2SYNC_GOOGLE_MOBILE_CLIENT_ID`
está definido mas o scheme correspondente não aparece na configuração do plugin. Passo a
passo em [Como configurar o tooling pendente](../guias/setup-tooling-pendente.md#rodar-o-app-android-localmente-com-o-login-do-google).

## `OAuthConfig` parametrizado por provedor

O que antes eram constantes fixas do módulo (`GOOGLE_AUTH_ENDPOINT`, `OAUTH_SCOPE`, ...) virou
campos de uma struct `OAuthConfig` (endpoint de autorização, endpoint de token, endpoint de
"quem sou eu", escopo, parâmetros extras da URL de autorização que pedem refresh token: cada
provedor tem sua própria convenção: Google usa `access_type=offline&prompt=consent`, Dropbox
usa `token_access_type=offline`, a Microsoft já cobre isso via o escopo `offline_access`). O
mecanismo de PKCE/loopback/deep-link em si (`authorize_interactive`, `exchange_code`,
`refresh_access_token`) não mudou: só passou a ler esses campos do `config` em vez de
constantes do Google hardcoded. `AuthManager::new_for(provider, ...)` monta o `OAuthConfig`
certo a partir das variáveis embutidas daquele provedor; no Google, a config escolhe o client
desktop ou o mobile conforme a plataforma do build, e o redirect mobile (`mobile_redirect`) só
existe no mobile.

## Armazenamento de tokens

- **Refresh token**: nunca em texto plano no disco. A interface `SecretStore`
  (`src-tauri/src/secrets.rs`) abstrai onde ele mora: `KeyringStore` usa o cofre nativo do SO
  no desktop (Credential Manager/Keychain/Secret Service); `SqliteSecretStore`, no mobile, onde
  a crate de keyring não tem suporte, grava numa tabela `secrets` do SQLite privado do app,
  com cada valor cifrado por uma chave do **Android Keystore** que nunca sai do Keystore. Um
  valor que não pode mais ser decifrado (por exemplo, depois de restaurar os dados em outro
  aparelho) é descartado: o usuário faz login de novo e um novo `device_id` é gerado. Os
  dados do app ficam fora do backup do dispositivo (`allowBackup="false"` no manifest). Cada
  provedor OAuth grava numa chave própria do cofre; trocar de provedor não sobrescreve nem
  invalida o refresh token de outro já conectado antes. A mesma interface também guarda o
  `device_id` estável usado na resolução de conflito (ver
  [Sincronização e conflitos](./sincronizacao-e-conflitos.md)).
- **Access token**: só em memória, renovado automaticamente quando faltam menos de 60s para
  expirar; nunca persiste.
- **Tokens nunca cruzam a boundary IPC.** O frontend só recebe `AuthStatus { connected, email, needsReauth }`.

## Configuração de credenciais (desenvolvimento)

O `build.rs` lê um `.env` na raiz em build-time e reexporta as variáveis `SLOT2SYNC_*` para o
`option_env!` do código (variável já exportada no shell tem precedência sobre o arquivo).
Por provedor, só o client ID é obrigatório:

| Provedor | Obrigatória | Opcionais |
| --- | --- | --- |
| Google Drive (desktop) | `SLOT2SYNC_GOOGLE_CLIENT_ID` | `SLOT2SYNC_GOOGLE_CLIENT_SECRET` (na prática obrigatória: o Google recusa a troca do code sem ela) |
| Google Drive (mobile) | `SLOT2SYNC_GOOGLE_MOBILE_CLIENT_ID` | nenhuma |
| Dropbox | `SLOT2SYNC_DROPBOX_CLIENT_ID` | `SLOT2SYNC_DROPBOX_MOBILE_REDIRECT` |
| OneDrive | `SLOT2SYNC_ONEDRIVE_CLIENT_ID` | `SLOT2SYNC_ONEDRIVE_MOBILE_REDIRECT` |

Sem o client ID de um provedor, o app sobe normalmente e registra um aviso no log; conectar
àquele provedor retorna um erro de credencial não configurada. Os botões de Dropbox e OneDrive
aparecem desativados na tela de login independentemente disso (ver
[Provedores de storage](./provedores-de-storage.md)).

Três detalhes do parser do `.env`: comentário na mesma linha entra no valor (comentários
sempre em linha própria); variável exportada no shell faz a linha do arquivo ser ignorada; e
os valores entram no binário na compilação, então, se um valor trocado não surtir efeito,
`cargo clean -p slot2sync` força a recompilação. Passo a passo de criação das credenciais em
cada console: veja o `.env.example` na raiz do repositório e o
[onboarding](../tutoriais/onboarding.md).
