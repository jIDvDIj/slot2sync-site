# Setup pendente de tooling

Já configurado e funcionando: hook de validação de mensagem de commit, release notes
automáticas, script de `AUTHORS`/`.mailmap`, lint e extração de i18n, builds
reproduzíveis (`SOURCE_DATE_EPOCH`), cobertura de testes (Codecov), verificação de
licenças (`cargo-deny`) e atestação de proveniência SLSA dos instaladores publicados
(`attest-build-provenance`, viável com o repositório público, ver
[Distribuição e confiança](../explicacao/distribuicao-e-confianca.md)). Os passos abaixo
são o que ainda exige ação manual.

## Rodar `npm install` no Windows depois de puxar uma dependência nova

O `node_modules` em `/mnt/c` é compartilhado entre Windows e WSL; uma dependência
adicionada só no `package-lock.json` (sem instalar do lado Windows) quebra
`npm run lint`/`build` no PowerShell com `Cannot find module`. No **PowerShell**:

```powershell
npm install
```

## Instalar o hook de commit num clone novo

O `.git/` não é versionado, então a instalação é feita uma vez por clone (no WSL e no
Windows o mesmo clone em `/mnt/c` compartilha o `.git/`):

```bash
sh scripts/install-hooks.sh
```

O hook rejeita commits fora do padrão `tipo(escopo): descrição`
(tipos: `feat|fix|docs|chore|refactor|test|style|perf|ci|build|merge`; merges e reverts
do git passam direto).

## Configurar o Codecov (para a cobertura aparecer)

O job `coverage` do CI roda os testes Rust e gera o relatório mesmo sem configuração,
mas o **upload** para o Codecov precisa do token:

1. Acesse [app.codecov.io](https://app.codecov.io) e faça login com a conta GitHub.
2. Ative o repositório `jIDvDIj/slot2sync` e copie o **Upload token**.
3. No GitHub: **Settings → Secrets and variables → Actions → New repository secret**
   - Nome: `CODECOV_TOKEN`
   - Valor: o token copiado.

Sem o token o CI **não quebra** (`fail_ci_if_error: false`), só não publica a cobertura.

## Validar o cargo-deny localmente (opcional, o CI já roda)

```bash
cargo install cargo-deny --locked
sh scripts/check-licenses.sh
```

Se um novo crate trouxer licença fora da lista, a decisão é explícita: adicionar a
licença ao `allow` do `src-tauri/deny.toml` (se compatível com distribuição) ou trocar
o crate.

## Proteção de branch: exigir apenas o check `ci-passed`

O CI tem um job gatekeeper (`ci-passed`) que agrega o resultado de todos os outros jobs.
Para ele valer como porteiro:

1. No GitHub: **Settings → Branches → regra da `main`** (criar se não existir).
2. Marcar **Require status checks to pass before merging**.
3. Selecionar como required checks **apenas**:
   - `ci-passed`: agrega todos os jobs do GitHub Actions;
   - `codecov/patch`: cobertura do código novo ≥ 80% (política em `codecov.yml`).

Os checks só aparecem na lista de seleção depois da **primeira execução** de cada um.

A opção do repositório que apaga a branch de origem no merge (**Settings → General →
Automatically delete head branches**) está ligada. Como a `main` só recebe PR vindo da
`develop`, cada promoção apaga a `develop` no GitHub, e ela precisa ser recriada a partir da
`main` em seguida (ou a opção desligada).
Abra o PR primeiro, configure depois. A partir daí, adicionar/remover jobs do CI exige
atualizar apenas o `needs` do `ci-passed`, sem mexer no GitHub.

Atenção com o `codecov/patch` required: PRs cujo diff "cobrível" seja só código
não-testável (shims de delegação para I/O real, wiring de setup) ficarão vermelhos: a
saída é acompanhar o PR com testes, ou um admin mergear com override consciente.

## Reativar o build e os checks Android

Os secrets de assinatura do Android ainda não existem no GitHub: os jobs `android`
(`release.yml`) e `android-check` (`ci.yml`) seguem com `if: false`. Passos para
reativar:

1. Criar os secrets no GitHub (**Settings → Secrets and variables → Actions**):
   `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEY_ALIAS` (`slot2sync`), `ANDROID_KEYSTORE_PASSWORD`
   e `SLOT2SYNC_GOOGLE_MOBILE_CLIENT_ID` (o client Android de release, ver a seção abaixo).
   A keystore é PKCS12, então a mesma senha vale para a keystore e para a chave.
2. Remover o `if: false` do job `android` (`release.yml`) e do `android-check` (`ci.yml`).
3. Devolver `android-check` à lista `needs` do job `ci-passed` no `ci.yml`.

O job `android` monta o scheme do Google a partir do secret, grava a configuração do plugin
`deep-link` num arquivo temporário do runner e o passa ao build com `--config`, no passo
"Register the Google scheme in the deep-link config". O CLI do Tauri para Android ignora a
variável de ambiente `TAURI_CONFIG`, por isso o arquivo. Nada disso fica no repositório.

## Rodar o app Android localmente com o login do Google

No Android, o login do Google volta ao app por um scheme derivado do client ID:
`1234-abc.apps.googleusercontent.com` vira `com.googleusercontent.apps.1234-abc`. O prefixo
é a parte do client ID antes de `.apps.googleusercontent.com`, a mesma que está em
`SLOT2SYNC_GOOGLE_MOBILE_CLIENT_ID` no `.env`.

Esse scheme não fica no `tauri.conf.json`, porque cada build usa um client diferente:

- **debug**: client Android cadastrado com o SHA-1 da keystore de debug, usado no emulador
  e no `tauri android dev`. Vem do `.env` local.
- **release**: client Android cadastrado com o SHA-1 da keystore de release, usado no APK
  publicado. Vem do secret `SLOT2SYNC_GOOGLE_MOBILE_CLIENT_ID` do GitHub.

O Google amarra cada client Android a um SHA-1 de assinatura, então os dois têm client IDs
e schemes diferentes. Nos dois, o esquema de URI personalizado precisa estar habilitado nas
configurações avançadas do client no Google Cloud Console; em clients novos ele vem
desligado.

Para rodar localmente, grave a configuração do plugin num arquivo a partir do `.env` e passe
esse arquivo com `--config` ao `tauri android dev` (ou `build`), na raiz do repositório. O
CLI do Tauri para Android ignora a variável de ambiente `TAURI_CONFIG`, então ela não serve
aqui. No **PowerShell**:

```powershell
$id = (Select-String -Path .env -Pattern '^SLOT2SYNC_GOOGLE_MOBILE_CLIENT_ID=(.*)$').Matches[0].Groups[1].Value.Trim().Trim([char[]]'"''')
$prefix = $id -replace '\.apps\.googleusercontent\.com$', ''
$conf = Get-Content src-tauri/tauri.conf.json -Raw | ConvertFrom-Json
$google = @{ scheme = @("com.googleusercontent.apps.$prefix"); pathPrefix = @('/oauth2redirect') }
$mobile = @($conf.plugins.'deep-link'.mobile) + $google
$file = Join-Path $env:TEMP 'slot2sync-deep-link.json'
ConvertTo-Json -Depth 10 -Compress @{ plugins = @{ 'deep-link' = @{ mobile = $mobile } } } | Set-Content $file
npm run tauri android dev -- --config $file
```

No **bash**:

```bash
prefix=$(sed -n 's/^SLOT2SYNC_GOOGLE_MOBILE_CLIENT_ID=//p' .env | tr -d "\"' \r")
prefix=${prefix%.apps.googleusercontent.com}
file="${TMPDIR:-/tmp}/slot2sync-deep-link.json"
PREFIX="$prefix" node -p '
  const mobile = require("./src-tauri/tauri.conf.json").plugins["deep-link"].mobile;
  mobile.push({ scheme: ["com.googleusercontent.apps." + process.env.PREFIX], pathPrefix: ["/oauth2redirect"] });
  JSON.stringify({ plugins: { "deep-link": { mobile } } })' > "$file"
npm run tauri android dev -- --config "$file"
```

O `--` depois do nome do script é necessário para o `npm` repassar `--config` ao CLI do
Tauri. Os comandos partem da lista de `tauri.conf.json` porque o arquivo é aplicado como
JSON merge patch, que troca o array inteiro: sem isso, o scheme do OneDrive sumiria.

Se o `--config` faltar ou trouxer o scheme de outro client, o `build.rs` interrompe o build
do Android com uma mensagem que cita o scheme esperado. Um APK gerado sem essa checagem (feito
fora do CLI do Tauri) mostra o sintoma: o login abre no navegador, a conta é escolhida e o
navegador não volta ao app.

Três armadilhas depois de rodar localmente:

- **O manifest fica com o scheme local.** O `tauri android dev` grava o scheme do Google no
  `AndroidManifest.xml` versionado. A CI recusa um PR cujo manifest contenha
  `com.googleusercontent.apps.`, então descarte essa mudança antes do commit:
  `git checkout -- src-tauri/gen/android/app/src/main/AndroidManifest.xml`.
- **Trocar de client pode manter o scheme antigo.** O plugin `deep-link` guarda em cache, no
  diretório de build do cargo, a configuração que gerou o manifest. Se depois de trocar o
  client ID o manifest continuar com o scheme anterior, limpe esse cache e rode de novo:
  `cargo clean -p tauri-plugin-deep-link --target <alvo>` (por exemplo,
  `aarch64-linux-android`).
- **Depois de restaurar o manifest, o APK pode sair sem o scheme.** O plugin não grava o
  manifest de novo enquanto o cache estiver válido, e o build termina sem erro, mas o login não
  volta ao app. O mesmo `cargo clean -p tauri-plugin-deep-link --target <alvo>` antes do
  próximo build resolve.

## Revisar periodicamente os ignores do cargo-audit

O job `audit` ignora `RUSTSEC-2026-0194` e `RUSTSEC-2026-0195` (`quick-xml` <0.41,
transitivo via `plist`/`tauri-winrt-notification`, sem correção possível por
`cargo update` enquanto esses parents não atualizarem). Quando atualizarem, rode
`cargo update --manifest-path src-tauri/Cargo.toml` e remova os `--ignore` do `ci.yml`.

## Itens sem data prevista

Ver [roadmap](../roadmap.md) para o que ainda não tem data, como assinatura/notarização
macOS (falta certificado Apple Developer) e a reativação dos jobs Android.
