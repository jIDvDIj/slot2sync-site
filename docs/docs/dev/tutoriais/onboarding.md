# Onboarding do desenvolvedor

Tutorial de onboarding para quem vai desenvolver no Slot2Sync: do clone do repositório até
rodar o app, buildar, validar a qualidade do código e entender por onde começar.

> Para a **visão geral do produto**, veja o
> [`README.md`](https://github.com/jIDvDIj/slot2sync#readme) do repositório de código.
> Para **arquitetura e decisões**, comece por [Arquitetura](../explicacao/arquitetura.md).

---

## 1. Pré-requisitos

O alvo de produção é **Windows nativo**. Instale, no Windows (**PowerShell como Administrador**):

| Ferramenta | Comando |
| --- | --- |
| **Rust** | `winget install Rustlang.Rustup` |
| **Microsoft C++ Build Tools** | `winget install Microsoft.VisualStudio.2022.BuildTools` → depois abra o VS Installer e marque a workload "Desenvolvimento para desktop com C++" |
| **WebView2** | `winget install Microsoft.EdgeWebView2Runtime` (já incluso no Windows 10/11 atualizados) |
| **Node.js** | ≥ 20 LTS (verifique com `node --version`) |

Referência oficial: [tauri.app/start/prerequisites](https://tauri.app/start/prerequisites/).

> **Sobre WSL2**: este repositório vive em `/mnt/c`, mas **`npm run tauri dev`/`build` deve
> rodar no Windows nativo (PowerShell)**: build dentro do WSL gera binário Linux, exige as
> libs `webkit2gtk` e sofre com I/O lento do 9p. Edite o código onde preferir; comandos
> `cargo check/test/clippy` rodam bem no WSL (veja a [seção 7](#7-ambiente-wsl-fixes-recorrentes)).

---

## 2. Clonar e instalar dependências

```bash
git clone <url-do-repo>
cd slot2sync
npm install                  # dependências do frontend
sh scripts/install-hooks.sh  # instala o hook que valida Conventional Commits
```

As dependências do Rust são baixadas automaticamente na primeira compilação
(`tauri dev`/`build` ou `cargo`).

> O hook `commit-msg` (versionado em `scripts/git-hooks/`) rejeita commits fora do padrão
> `tipo(escopo): descrição`. Como o diretório `.git/` não é versionado, a instalação precisa
> ser feita uma vez por clone.

---

## 3. Configurar as credenciais OAuth

Sem credenciais o app **sobe normalmente**, mas conectar ao Drive retorna um erro de
credencial não configurada. Para habilitar o Drive no desktop:

1. Crie um projeto no [Google Cloud Console](https://console.cloud.google.com/), ative a
   **Google Drive API**, configure a OAuth consent screen (tipo External, sua conta como
   test user) e crie uma credencial **OAuth Client ID** do tipo **Aplicativo para
   computador** (Desktop app). Não há URI de redirect a registrar: o login usa loopback em
   `127.0.0.1`.
2. Copie `.env.example` → `.env` na raiz e preencha:

   ```
   SLOT2SYNC_GOOGLE_CLIENT_ID=seu-client-id
   SLOT2SYNC_GOOGLE_CLIENT_SECRET=seu-secret
   ```

   O secret é necessário: o token endpoint do Google recusa a troca do code sem ele. Num app
   instalado ele não é confidencial. Comentários no `.env` ficam sempre em linha própria (um
   `# nota` na mesma linha entra no valor).

O `src-tauri/build.rs` injeta essas variáveis em build-time (variáveis do shell têm
precedência sobre o `.env`). O escopo OAuth é `drive.file`: o app só enxerga o que ele
mesmo cria. Para o login do Google no Android, que usa outro client e outra variável, veja
[Rodar o app Android localmente](../guias/setup-tooling-pendente.md#rodar-o-app-android-localmente-com-o-login-do-google).

Não é preciso configurar nada para testar a **pasta local/de rede**: ela não usa OAuth. Já
Dropbox (`SLOT2SYNC_DROPBOX_CLIENT_ID`) e OneDrive (`SLOT2SYNC_ONEDRIVE_CLIENT_ID`) têm o
backend pronto, mas os botões ficam desativados na UI, ver
[Provedores de storage](../explicacao/provedores-de-storage.md).

> Fluxo PKCE, clients por plataforma e armazenamento de segredos:
> [Autenticação](../explicacao/autenticacao.md).

---

## 4. Rodar em desenvolvimento

No **PowerShell** (Windows nativo):

```bash
npm run tauri dev      # compila o Rust na 1ª vez e abre a janela "Slot2Sync"
```

Na primeira execução a janela abre na tela de escolha do provedor de armazenamento, com o
campo de nome do dispositivo. A pasta local/de rede funciona sem credencial nenhuma e serve
para confirmar a boundary `invoke` → Rust de ponta a ponta.

---

## 5. Build de produção

```bash
npm run tauri build    # gera o instalador/binário de produção
```

Logs de operação ficam no diretório de logs do app
(`%LOCALAPPDATA%\com.slot2sync.app\logs` no Windows), com rotação diária
(`slot2sync.log.AAAA-MM-DD`).

---

## 6. Qualidade de código

Rode antes de abrir um PR: é o que a CI valida:

```bash
# Frontend
npm run lint            # ESLint (inclui i18next/no-literal-string p/ strings hardcoded)
npm run format:check    # Prettier (--check); `npm run format` aplica
npm run build           # tsc + vite build (o que a CI roda em PR)
npm run i18n:check      # paridade de chaves en ⇄ pt (via tsc)
npm run i18n:extract    # auditoria: chaves usadas × definidas (órfãs/faltando)

# Backend Rust
cargo fmt    --manifest-path src-tauri/Cargo.toml     # rustfmt
cargo clippy --manifest-path src-tauri/Cargo.toml     # lints
cargo test   --manifest-path src-tauri/Cargo.toml     # testes unitários
cargo test   --manifest-path src-tauri/Cargo.toml <nome_do_teste>   # um único teste
sh scripts/check-licenses.sh                          # licenças das deps (cargo-deny)
```

- **CI** (`.github/workflows/ci.yml`): em cada PR roda, em jobs paralelos:
  `lint`/`format:check`/`i18n:check`/`build` do frontend, mais uma guarda que recusa o
  `AndroidManifest.xml` com um scheme de OAuth do Google (sobra de um `tauri android dev`
  local, ver [Setup de tooling pendente](../guias/setup-tooling-pendente.md#rodar-o-app-android-localmente-com-o-login-do-google));
  testes Rust em **Windows e Linux**; `clippy` (warnings bloqueantes); `cargo audit`
  (RustSec); varredura de segredos no diff (`gitleaks`); licenças (`cargo-deny`); cobertura
  (`cargo-tarpaulin` → Codecov). O job **`ci-passed`** agrega tudo: é o único required check
  da proteção de branch. O check Android (`cargo check` do target mobile) está desativado.
- **Branches**: o trabalho sai de `develop` e volta por PR para ela; a `main` só aceita PR
  vindo da `develop` (workflow `branch-guard.yml`). O repositório apaga a branch de origem
  ao fazer merge de um PR, e isso inclui a `develop` quando ela é mergeada na `main`: depois
  desse merge, a `develop` precisa ser recriada a partir da `main`.
- **Release** (`.github/workflows/release.yml`): todo push na `main` calcula a próxima
  versão pelos Conventional Commits (`fix` → patch, `feat` → minor), cria a tag
  `app-vX.Y.Z`, monta as release notes (`relnotes/vX.Y.md`, quando existe, mais as notas
  geradas pela API do GitHub) e builda e publica para macOS (Apple Silicon e Intel), Linux
  e Windows, validando antes os secrets de credenciais do Google. Um bump de major só sai
  quando o milestone `vN.0` correspondente estiver concluído; antes disso, vira minor. Os
  instaladores recebem atestação de proveniência SLSA, e os artefatos de atualização
  automática são gerados quando existe a chave de assinatura do updater. Os jobs Android
  existem mas estão desativados (`if: false`): o release publica só os builds desktop, com
  as credenciais do Google. Dropbox e OneDrive não entram no build de release.

---

## 7. Ambiente WSL (fixes recorrentes)

Se você desenvolve a partir do WSL2 (com o repo em `/mnt/c`):

- **Rust não está instalado no WSL**: o `winget` instala apenas no Windows. Para usar
  `cargo check/clippy/test` no WSL, instale o Rust separadamente:

  ```bash
  curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
  # responda "1" (default); depois recarregue:
  source ~/.cargo/env
  ```

- **Cargo lento / poluindo o `/mnt/c`**: exporte um target dir fora do 9p antes dos comandos
  cargo:

  ```bash
  export CARGO_TARGET_DIR=$HOME/.cache/slot2sync-target
  ```

  Coloque esse `export` no seu `~/.bashrc` ou `~/.zshrc` para não precisar repetir.

- **`Cannot find module @rollup/rollup-linux-x64-gnu`** ao rodar `npm run build`: o
  `node_modules` em `/mnt/c` é compartilhado entre Windows e WSL, e cada `npm install` de um
  lado remove o binário nativo do outro. Correção (aplicar direto, acontece quase toda sessão):

  ```bash
  npm install --no-save @rollup/rollup-linux-x64-gnu
  ```

---

## 8. Por onde começar no código

```
src-tauri/src/        # Backend Rust: TODA a lógica de negócio
├── lib.rs            # run(): setup comum + delega para platform/desktop ou platform/mobile
├── commands.rs       # Boundary #[tauri::command]: toda ela vive aqui
├── state.rs          # AppState (auth, db, engine, last_sync)
├── constants.rs      # Pastas do Drive, chaves keyring, triggers (sem magic strings)
├── secrets.rs        # Trait SecretStore: KeyringStore (desktop) / SqliteSecretStore cifrado (mobile)
├── platform/         # Código exclusivo por plataforma (tray, watcher, autostart vs. init mobile)
├── auth/             # OAuth2 + PKCE parametrizado por provedor, refresh automático de token
├── remote/            # Trait RemoteProvider + tipos genéricos (todo provedor implementa isto)
├── drive/, dropbox/, onedrive/, folder/  # Implementações concretas de RemoteProvider
├── emulator/          # Perfis declarativos (profiles.toml) + detecção
├── storage/            # SQLite: manifest, fila offline, emuladores, settings, conflicts
├── sync/               # SyncEngine (diff, conflitos, upload/download) sobre a trait LocalStorage
└── watcher/             # Monitor de processos e de filesystem → gatilhos de sync
src/                  # Frontend React: UI "burra", só invoke/emit
├── components/       # Telas e modais
├── hooks/            # Auth, descoberta, sync, conflitos, settings
├── lib/ipc.ts        # Único lugar que chama invoke()
└── types/ipc.ts      # Espelho TS das structs Rust + nomes de eventos
```

> **Separação desktop / mobile**: código exclusivo do desktop é guardado com `#[cfg(desktop)]`
> e vive em `platform/desktop.rs` (bandeja, watcher, autostart) ou em blocos `#[cfg(desktop)]`
> em `commands.rs`. O `SyncEngine` e todo o core de sync são agnósticos de plataforma: operam
> sobre a trait `LocalStorage`, não sobre `std::fs` diretamente. Detalhes práticos em
> [Como adicionar código por plataforma](../guias/como-adicionar-plataforma.md).

Leituras recomendadas, nesta ordem:

1. [Arquitetura](../explicacao/arquitetura.md): o mapa geral, fluxo de dados e gatilhos de sync.
2. [Referência da boundary IPC](../referencia/boundary-ipc.md): catálogo de comandos, eventos e tipos.
3. O documento de `explicacao/` ou `referencia/` da área que você vai mexer, veja o [índice](../index.md).

> **Atenção à boundary tripla**: toda struct/enum que cruza Rust↔TS aparece em três lugares:
> a struct Rust (`#[serde(rename_all = "camelCase")]`), a interface em `src/types/ipc.ts` e
> o wrapper em `src/lib/ipc.ts`. Ao mexer em uma, atualize as três. Detalhes no
> [Referência IPC](../referencia/boundary-ipc.md).

---

## 9. Fluxo de contribuição

Processo de PR, convenção de commits, credenciais de desenvolvimento e o que evitar num PR
estão em
[`CONTRIBUTING.md`](https://github.com/jIDvDIj/slot2sync/blob/main/CONTRIBUTING.md), no
repositório de código, leia antes de abrir um Pull Request.

- **Documentação**: mudança relevante ou decisão técnica nova? Atualize a página
  correspondente aqui em [Para desenvolvedores](../index.md) ou
  [Referência técnica](../referencia/boundary-ipc.md), e registre a decisão em
  [decisoes/decisoes-tecnicas.md](../decisoes/decisoes-tecnicas.md).
- **Antes do PR**: rode os checks da [seção 6](#6-qualidade-de-codigo): lint, format e build
  precisam passar na CI.
