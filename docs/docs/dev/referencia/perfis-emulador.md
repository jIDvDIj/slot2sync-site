# Referência: Perfis de emulador

Como o Slot2Sync reconhece emuladores e monta o `EmulatorProfile` que alimenta o sync.
Fonte de verdade: `src-tauri/src/emulator/mod.rs`, `profiles.rs` e `profiles.toml`.

## `EmulatorProfile`

```rust
pub struct EmulatorProfile {
    pub name: String,               // nome canônico, também nome da pasta no provedor remoto
    pub root_path: PathBuf,         // pasta raiz selecionada pelo usuário
    pub saves_paths: Vec<PathBuf>,     // relativos a root_path
    pub config_paths: Vec<PathBuf>,    // relativos a root_path
    pub state_paths: Vec<PathBuf>,     // relativos a root_path
    pub exclude_patterns: Vec<String>, // padrões glob ignorados no sync (ex.: "*.tmp", "cache/**")
}
```

`exclude_patterns` vem com um default por emulador definido no catálogo, mas o usuário
pode editá-lo na página do emulador (comando `set_exclude_patterns`).

## Catálogo declarativo (`profiles.toml`)

O Slot2Sync **não** tem um módulo Rust por emulador. Cada emulador conhecido é uma
entrada `[[emulator]]` em `src-tauri/src/emulator/profiles.toml`, embutida no binário
via `include_str!` e parseada uma vez (`OnceLock`). Campos:

| Campo | Uso |
| --- | --- |
| `name` | Nome canônico, usado como pasta no provedor remoto ativo. |
| `process_names` | Nomes de processo do SO, para o process watcher. |
| `base_candidates` | Candidatos a "base" relativos à raiz: o primeiro que existir é usado. Vazio = a própria raiz. Se nenhum existir, a detecção tenta a própria pasta escolhida como base, desde que o perfil tenha `markers` ou `required` para confirmar. |
| `required` | Pastas que TODAS precisam existir sob a base (E lógico). |
| `markers` | Pastas das quais AO MENOS UMA precisa existir sob a base (OU lógico). |
| `saves` / `states` / `config` | Pastas a sincronizar, relativas à base. |
| `exclude` | Padrões glob ignorados por padrão (ex.: temporários e cache do próprio emulador). |
| `data_dirs.{windows,macos,linux}` | Locais padrão de instalação, com placeholders (`{documents}`, `{localappdata}`, `{appdata}`, `{config}`, `{home}`) resolvidos via crate `dirs`. Usado pela descoberta automática. Inclui variantes Flatpak (Steam Deck/EmuDeck) no Linux. |
| `registry.uninstall_names` / `registry.app_paths` | Só Windows: confirmam a instalação e apontam a pasta do programa (`InstallLocation`; na falta dela, `UninstallString` ou `DisplayIcon`). |
| `steam_dirs` | Nomes de pasta em `steamapps/common`, procurados em todas as bibliotecas da Steam. |
| `portable_markers` / `portable_unless` | Arquivos ao lado do programa que indicam (ou desfazem) uma instalação portátil. |
| `data_in_install_dir` | O programa guarda os dados na própria pasta (RetroArch). |

Hoje o catálogo tem quatro entradas:

| Emulador | Base | Saves | Savestates | Config |
| --- | --- | --- | --- | --- |
| PPSSPP | `PSP` ou `memstick/PSP` (o que existir primeiro), ou a própria pasta escolhida quando ela já é a `PSP` | `SAVEDATA` | `PPSSPP_STATE` | `SYSTEM` |
| PCSX2 | a própria raiz (exige `inis` e mais um marcador entre `memcards`/`sstates`/`bios`) | `memcards` | `sstates` | `inis` |
| RetroArch | a própria raiz (exige `saves` ou `states`) | `saves` | `states` | (nenhuma) |
| DuckStation | a própria raiz (exige `memcards` ou `savestates`) | `memcards` | `savestates` | (nenhuma) |

Cada uma tem sua própria lógica de base/marcadores (PPSSPP tem base relocável `PSP/` ou
`memstick/PSP/`; PCSX2 exige `inis/` e mais um marcador secundário; RetroArch e
DuckStation não têm pasta de config sincronizável no catálogo, só saves e savestates).
É exatamente esse tipo de diferença que motivou os campos
`base_candidates`/`required`/`markers` serem independentes em vez de uma regra única.

A coluna Config descreve o catálogo; a categoria `config` está desativada no backend (ver
[Configurações](../explicacao/configuracoes.md#o-que-saiu-daqui-categorias-de-sync-e-padroes-de-exclusao)),
então só saves e savestates sincronizam hoje.

O recuo para a própria pasta escolhida existe por causa do Android: o seletor de pastas do
sistema não concede a raiz do armazenamento, então a pessoa escolhe a pasta do emulador em si
(por exemplo, `PSP`).

## Três caminhos para registrar um emulador

1. **Detecção automática numa pasta** (`detect_emulator` no desktop; `detect_emulator_mobile`
   numa árvore SAF no Android): o usuário aponta uma pasta raiz; o backend testa cada spec do
   catálogo contra ela. `None` = nenhum casou.
2. **Descoberta automática de instalações** (`discover_emulators`): varre os
   `data_dirs` do SO atual e, no Windows, o registro e as bibliotecas da Steam. Cada
   instalação vira um item com o caminho (duas instalações do RetroArch aparecem
   separadas; só uma por emulador é cadastrada). Um emulador instalado sem saves também é
   listado, com `hasSaves` falso, apontando para a pasta onde ele vai gravar. Quando a
   pasta é desconhecida, `profile` vem nulo e a pessoa escolhe a pasta. A UI chama
   `add_emulator` com a raiz e o nome, e o backend cria as pastas de saves e savestates
   que faltarem.
3. **Fallback manual** (`add_emulator_manual`): para instalações portáteis ou
   emuladores fora do catálogo: o usuário informa nome e pastas (saves/savestates/config)
   relativas à raiz (no desktop, as que não existirem são criadas). Caminhos absolutos ou com `..` são rejeitados; ao menos uma
   categoria precisa ter pasta. Um emulador manual não tem `process_names`, então os
   gatilhos `emulator-start`/`emulator-stop` não disparam para ele, mas sync `manual` e
   `startup` continuam funcionando normalmente.

## Adicionar um emulador ao catálogo

Editar `profiles.toml` é a única mudança necessária para suportar um emulador novo que
siga o padrão de detecção por marcadores de filesystem: não é preciso escrever código
Rust. Passo a passo completo, com exemplo prático e checklist, em
[Como adicionar um emulador](../guias/como-adicionar-emulador.md).

Emuladores que não seguem esse padrão (sem marcadores de filesystem estáveis, ou com
lógica de detecção que não se encaixa em `base_candidates`/`required`/`markers`) exigem
mudança em `profiles.rs`, não só no TOML.
