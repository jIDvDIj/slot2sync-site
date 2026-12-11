# Referência: Status da portabilidade multiplataforma

> **Objetivo**: disponibilizar o Slot2Sync em **Windows, Linux, macOS, Steam Deck,
> Android e iOS**, a partir do app desktop Tauri v2. Esta página é a fonte única do
> status por fase.

## Estratégia

O Tauri v2 cobre as seis plataformas (desktop: Windows/macOS/Linux; mobile:
Android/iOS). O núcleo do Slot2Sync é agnóstico: o `SyncEngine` opera sobre
`SyncTarget` (rótulo + listas de caminhos) e não conhece emulador nem SO, o que torna a
portabilidade viável sem reescrever a lógica de sync.

A diferença essencial entre desktop e mobile não é linguagem/framework, é o **modelo de
acesso a arquivos e de gatilhos**:

| Aspecto | Desktop | Mobile (Android/iOS) |
| --- | --- | --- |
| Gatilhos de sync | abrir o app, abrir/fechar emulador (`sysinfo`), mudança de arquivo, verificação periódica, manual, sair pela bandeja | abrir o app, voltar ao app (bidirecional), sair para segundo plano (só envio), manual; não há como detectar o emulador (sandbox) |
| Acesso aos saves de outro app | caminho de filesystem direto | Concessão explícita (SAF / Document Picker) |
| "Subir com o sistema" (autostart) | sim | não existe |
| Bandeja / janela escondível | sim | não existe (webview único) |
| Segredos (refresh token, `device_id`) | Credential Manager / Keychain / Secret Service | Android: SQLite privado com valores cifrados por chave do Android Keystore; iOS: não implementado |
| Redirect do OAuth | loopback em `127.0.0.1` | deep link (custom scheme por provedor) |
| Provedor "pasta local/de rede" | sim (diálogo nativo de pasta) | não (nenhum caminho de filesystem direto sem SAF) |

Decisão de produto: no mobile o modelo é "configura a pasta uma vez e sincroniza ao abrir,
ao voltar ao app e ao sair dele", sem monitorar o emulador.

## Status por fase

| Fase | Descrição | Status |
| --- | --- | --- |
| 0: Compilação mobile (cfg gating) | `sysinfo`/autostart/tray/watcher isolados atrás de `#[cfg(desktop)]`; validado compilando para `aarch64-linux-android` via NDK. | ✅ Concluída |
| 1: Desktop completo (Linux/Steam Deck/macOS) | Descoberta e perfis já são cross-platform (`data_dirs` por SO, incluindo caminhos Flatpak de Steam Deck/EmuDeck). Builds `.dmg`/`.deb`/AppImage já rodam via runners hospedados do GitHub Actions (`macos-latest`/`ubuntu-22.04` em `release.yml`), sem depender de máquina própria. O que falta é notarização/assinatura Apple e o empacotamento Flatpak específico (o Tauri não gera Flatpak nativamente). | 🟡 Em andamento |
| 2: Abstração de storage (`LocalStorage`/`FileLoc`) | Todo I/O do engine isolado atrás do trait; `DesktopStorage` implementa via `tokio::fs`. | ✅ Concluída |
| 3: Scaffolding Android | SDK/NDK, `tauri android init`, APK debug em device físico. | ✅ Concluída |
| 4: Plugin nativo de acesso a saves (SAF/bookmarks) | Lado Rust (`MobileStorage`, `PluginBridge`) pronto e validado por compilação Android. Esqueleto Kotlin (`StoragePlugin.kt`) escrito, não validado em device. iOS (Swift) não implementado. | 🟡 Interface Rust pronta |
| 5: OAuth mobile (deep link) | Client Google do tipo Android com redirect no scheme do client ID invertido, passado ao build por `--config`; Dropbox e OneDrive com redirect próprio por variável de build. Sem servidor intermediário. | ✅ Concluída |
| 6: Keyring mobile (`SecretStore`) | Trait `SecretStore`; `KeyringStore` (desktop) e `SqliteSecretStore` (mobile, tabela `secrets`, valores cifrados por um plugin nativo com chave do Android Keystore). Dados do app fora do backup do dispositivo. Plugin equivalente no iOS não implementado. | ✅ Android |
| 7: Gatilhos e UI mobile | `resume`/`pause` como gatilhos de sync; `AddEmulatorDialog`/`SettingsPage` e outros componentes adaptados por plataforma (`usePlatform`/`isMobile`). | ✅ Concluída |
| 8: Empacotamento e distribuição mobile | Assinatura do APK pela keystore de release (lida de `keystore.properties`, gerado só no CI) e job `android` no `release.yml` existem, mas os jobs `android` e `android-check` seguem com `if: false`: o release publica só os builds desktop. iOS (App Store) não iniciado. | 🟡 Desativado no CI |

## Onde rodar o quê

| Tarefa | Onde |
| --- | --- |
| `cargo check/test/clippy` (fases 0 e 2) | WSL (com `CARGO_TARGET_DIR`) |
| `tauri dev/build` desktop | Windows nativo (PowerShell) |
| `tauri android init/dev/build` | Linux/Windows/macOS com Android SDK/NDK |
| `tauri ios init/dev/build` | Somente macOS com Xcode |
| Empacotamento Flatpak / Steam Deck | Linux |
| Notarização macOS / assinatura iOS | macOS + conta Apple Developer |

## Riscos principais

- **Sandbox de armazenamento mobile**: se o emulador guardar saves em local inacessível
  (ex.: `Android/data/` no Android 11+, ou app iOS sem `UIFileSharingEnabled`), o sync
  vira import/export manual de arquivo. Varia por emulador.
- **Keyring Android**: sem suporte pronto na crate `keyring`, daí o `SecretStore`
  próprio via SQLite, com os valores cifrados pelo Android Keystore.
- **iOS**: custo de conta Apple Developer + revisão da App Store; prioridade menor que
  Android dado o sandbox mais rígido.
