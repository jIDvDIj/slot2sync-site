# Arquitetura

## Visão geral

Slot2Sync é um app Tauri v2 com dois lados bem separados:

- **Frontend** (`src/`): React + TypeScript + Vite. Responsável apenas por apresentação
  e interação. Dispara comandos via `invoke()` e reage a eventos via `listen()`.
- **Backend/Core** (`src-tauri/`): Rust. Concentra 100% da lógica de negócio: autenticação,
  sincronização, monitoramento de processos, persistência.

A comunicação acontece exclusivamente pela **boundary do Tauri**: comandos
(`#[tauri::command]` ↔ `invoke`) e eventos (`emit` ↔ `listen`), catalogados em
[Referência: Boundary IPC](../referencia/boundary-ipc.md).

## Diagrama de componentes

```
┌─────────────────────────── Slot2Sync (Tauri v2) ────────────────────────────┐
│                                                                              │
│  ┌─────────── Frontend (React + TS + Vite) ───────────┐                     │
│  │  componentes de tela ─ hooks (useAuth, useEmulators,│                     │
│  │  useSyncEvents, ...) ─ lib/ipc.ts (invoke tipado)   │                     │
│  └───────┼──────────────────────────┼──────────────────┘                    │
│          │ invoke()                 │ listen()                              │
│  ════════▼══════════ BOUNDARY TAURI ┴══════════════════════════════         │
│          │                          │                                       │
│  ┌───────▼──────────┐      ┌────────┴────────┐                              │
│  │   commands.rs    │      │    events/      │   (src-tauri)                │
│  └───────┬──────────┘      └────────▲────────┘                              │
│          │                          │                                       │
│  ┌───────▼──────────────────────────┴──────────────────────────────┐        │
│  │                      AppState (state.rs)                        │        │
│  │                                                                 │        │
│  │   ┌────────┐   ┌─────────────────────┐   ┌──────────────────┐   │        │
│  │   │  auth  │──▶│     SyncEngine      │◀──│  watcher (proc.  │   │        │
│  │   │ OAuth2 │   │       (sync)        │   │  + filesystem)   │   │        │
│  │   │  PKCE  │   │ diff · conflitos ·  │   │  → emulator:     │   │        │
│  │   │secrets │   │ fila offline        │   │    status        │   │        │
│  │   └────────┘   └──────┬──────┬───────┘   └──────────────────┘   │        │
│  │                       │      │                                  │        │
│  │              ┌────────▼─────────┐  ┌─▼─────────┐   ┌───────────────┐   │        │
│  │              │ remote::Remote-  │  │  storage  │   │   emulator    │   │        │
│  │              │ Provider (trait) │  │ rusqlite  │   │  profiles.toml│   │        │
│  │              │ drive/dropbox/   │  │ manifest, │   │  + discovery  │   │        │
│  │              │ onedrive/folder  │  │ fila, cfg │   └───────────────┘   │        │
│  │              └────┬─────────────┘  └───────────┘                       │        │
│  └───────────────────┼─────────────────────────────────────────────┘        │
│                      │ HTTPS (ou I/O local, no provedor de pasta)            │
└──────────────────────┼───────────────────────────────────────────────────────┘
                       ▼
     Google Drive API v3 / Dropbox API v2 / Microsoft Graph / pasta local
        Slot2Sync/ ─ <Emulador>/ ─ {saves,savestates,config}/ ─ sync_manifest.json
```

O `SyncEngine` nunca fala diretamente com uma API de nuvem: só com o trait
`remote::RemoteProvider`, implementado por cada um dos quatro provedores concretos. Detalhes
em [Provedores de storage](./provedores-de-storage.md).

## Fluxo de dados de um sync

```
gatilho ──▶ SyncEngine.sync_*()
                │
                ├─ 1. auth.status() ........... conectado? senão aborta
                ├─ 2. storage: lista emuladores configurados (categorias/exclusões aplicadas)
                │
                └─ para cada emulador, para cada categoria habilitada:
                     ├─ 3. remote.ensure_category_folder() . cria/acha pasta no provedor ativo
                     ├─ 4. remote.list_tree() ............... estado remoto
                     ├─ 5. diff.scan_local_bases() ......... estado local (disco, com hash)
                     ├─ 6. storage.manifest.list() ......... estado do último sync
                     ├─ 7. diff.build_plan() ............... une os 3 + conflict.decide()
                     └─ 8. executa o plano (concorrência limitada):
                          ├─ upload / download via remote (retry/backoff, Batch API no Drive quando aplicável)
                          ├─ atualiza manifest (SQLite)
                          ├─ emite sync:progress
                          └─ falha de rede/arquivo em uso → fila offline
                │
                ├─ publica sync_manifest.json no provedor ativo (snapshot de diagnóstico)
                └─ emite sync:completed (SyncSummary)
```

Detalhes do motor de diff/conflito em [Sincronização e conflitos](./sincronizacao-e-conflitos.md).

## Os gatilhos de sincronização

Todos convergem para o mesmo ponto de entrada do `SyncEngine`, o que mantém o comportamento
idêntico independente de quem disparou.

| Gatilho | Origem | Direção | Plataforma |
| --- | --- | --- | --- |
| `startup`: iniciar o Slot2Sync | setup do Tauri | Bidirecional | desktop e mobile |
| `manual`: sincronizar agora | comando `sync_now` / tray | Bidirecional | desktop e mobile |
| `shutdown`: sair pela tray | handler do menu "Quit", antes de `app.exit` | Bidirecional | desktop |
| `emulator-start`: emulador abriu | process watcher | Remoto → Local | desktop |
| `emulator-stop`: emulador fechou | process watcher | Local → Remoto | desktop |
| `file-change`: arquivo mudou no disco (com debounce) | filesystem watcher (`notify`) | Local → Remoto | desktop |
| `scheduled`: verificação periódica | timer com jitter de ±25% | Bidirecional | desktop |
| `foreground`: app voltou à tela | evento `tauri://resume` | Bidirecional | mobile |
| `background`: app foi para segundo plano | evento `tauri://pause` | Local → Remoto | mobile |

Só `startup`, `emulator-start` e `emulator-stop` têm toggle em
[Configurações](./configuracoes.md#sincronizacao-automatica-verificacao-periodica-e-banda-aba-sincronizacao);
`scheduled` tem o intervalo configurável (0 desliga). `manual`, `shutdown`, `file-change`,
`foreground` e `background` não são desativáveis pelo usuário. A verificação periódica e o
`file-change` não disparam enquanto algum emulador estiver aberto, e nenhum gatilho
sincroniza um emulador com conflito pendente.

## Módulos do backend

Árvore atual de `src-tauri/src/`:

| Módulo | Responsabilidade |
| --- | --- |
| `commands.rs` | Boundary única: todos os `#[tauri::command]`. Sem lógica de negócio: só orquestra os módulos abaixo. |
| `events/` | Nomes dos eventos emitidos ao frontend (`mod.rs`) e o barramento interno (`bus.rs`) pelo qual o motor publica eventos, repassados ao frontend por uma ponte no `lib.rs`. |
| `constants.rs` | Nomes de pastas do Drive, chaves de segredo, parâmetros de runtime: zero magic strings no resto do código. |
| `error.rs` | `AppError` unificado, serializado para o frontend como `{ code, message, detail }`. |
| `state.rs` | `AppState` gerenciado pelo Tauri: handles de `auth`, `db`, `engine`, `last_sync`, `storage`, cliente HTTP e `SecretStore` compartilhados, e o controle de desligamento. |
| `auth/` | OAuth2 + PKCE parametrizado por provedor, troca/renovação de token. |
| `secrets.rs` / `secret_cipher.rs` | Trait `SecretStore`: abstrai onde o refresh token e o `device_id` são guardados (keyring no desktop; no mobile, SQLite com valores cifrados por chave do Android Keystore, via `secret_cipher.rs`). Ver [Autenticação](./autenticacao.md). |
| `remote/` | Trait `RemoteProvider` (a única porta que o `SyncEngine` conhece), tipos genéricos e transporte HTTP com retry/backoff compartilhado pelos provedores OAuth. Ver [Provedores de storage](./provedores-de-storage.md). |
| `drive/`, `dropbox/`, `onedrive/`, `folder/` | Implementações concretas de `RemoteProvider`: API do Google Drive v3, API v2 do Dropbox, Microsoft Graph, e leitura/escrita direta numa pasta local/de rede. |
| `emulator/` | Catálogo declarativo de perfis (`profiles.toml`) e detecção/descoberta automática. Ver [Referência: Perfis de emulador](../referencia/perfis-emulador.md). |
| `storage/` | SQLite: manifest de sync, fila offline, emuladores configurados, conflitos, estatísticas, cache de pastas do Drive. |
| `sync/` | `SyncEngine`: diff, resolução de conflito, orquestração das transferências, abstração de storage local (`LocalStorage`/`FileLoc`, desktop e mobile). |
| `watcher/` | Monitor de processos (abre/fecha emulador) e monitor de filesystem, ambos alimentando os gatilhos automáticos. |
| `platform/` | Código específico de plataforma (`desktop.rs`/`mobile.rs`) atrás de uma interface comum: autostart, seleção de pasta, etc. |
| `games/` | Tradução de serial de jogo para nome legível, usada para agregar `SyncedGame`. |
| `backups.rs` / `versioning.rs` | Backup local antes de sobrescritas e histórico de versões arquivadas por arquivo. |
| `device.rs` | Identidade estável do dispositivo (UUID), usada para atribuir autoria de conflito. |

O frontend (`src/`) segue o mesmo princípio: as cinco telas ficam em `pages/`, a navegação
(barra lateral/abas, barra superior) em `shell/`, componentes reutilizáveis em `components/`,
lógica de busca/estado por assunto em `hooks/` (um hook por domínio: auth, emuladores,
configurações, eventos de sync, etc.), e toda chamada `invoke` passa por `lib/ipc.ts`. Ver
[UI e tray](./ui-e-tray.md) para a navegação e o sistema de design.

## Estrutura remota

Criada automaticamente, de forma idempotente, com escopo restrito ao próprio app (`drive.file`
no Drive; App Folder no Dropbox; pasta especial `approot` no OneDrive): o mesmo layout lógico
vale para os quatro provedores, só muda como cada um materializa "pasta". A pasta `config/`
faz parte do layout, mas a categoria está desativada no backend, então nada é enviado para
ela hoje:

```
Slot2Sync/
├── <Emulador>/
│   ├── saves/
│   ├── savestates/
│   └── config/
└── sync_manifest.json   ← snapshot do estado de sync (diagnóstico/bootstrap)
```

No provedor de pasta local/de rede, isso é literalmente essa árvore de diretórios dentro do
caminho escolhido pelo usuário, sem API nenhuma envolvida.

> A **fonte de verdade operacional** do manifest é a tabela SQLite local. O
> `sync_manifest.json` é um snapshot exportado a cada sync. Veja
> [Decisões técnicas](../decisoes/decisoes-tecnicas.md#manifest-sqlite-snapshot-json).
