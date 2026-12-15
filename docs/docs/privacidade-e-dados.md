# Política de Privacidade

Vigente desde 15 de dezembro de 2026. Contato: [contato@slot2sync.com](mailto:contato@slot2sync.com).

Esta política descreve como o aplicativo Slot2Sync, um projeto de código aberto, acessa, usa,
armazena e compartilha dados, incluindo os dados da sua conta Google. O Slot2Sync não opera
servidores que recebam os seus dados: o aplicativo conversa direto com o Google, a partir do
seu dispositivo.

## Dados da sua conta Google

Ao conectar o Google Drive, o aplicativo pede três permissões:

| Permissão | Para que é usada |
| --- | --- |
| `openid` e `email` | Obter o endereço de e-mail da conta, para mostrar no aplicativo qual conta está conectada |
| `drive.file` | Criar, ler e atualizar os arquivos que o próprio Slot2Sync grava no seu Google Drive |

O e-mail e os tokens de acesso ficam guardados no seu dispositivo. O e-mail também é
registrado no arquivo de log local do aplicativo.

## Dados gravados no seu Google Drive

Além dos saves e savestates, o aplicativo grava na pasta `Slot2Sync` informações usadas na
sincronização: nomes dos arquivos (que podem identificar os jogos), datas, tamanhos, códigos
de verificação do conteúdo, o nome que você deu ao dispositivo e um identificador gerado para
ele.

## Compartilhamento e uso dos dados

Os dados são usados apenas para sincronizar os seus arquivos e mostrar o estado da
sincronização no aplicativo. O Slot2Sync não vende, não aluga e não transfere dados a
terceiros, não os usa para publicidade e não os usa para treinar modelos de inteligência
artificial. O desenvolvedor não tem acesso à sua conta nem aos seus arquivos.

O uso e a transferência, pelo Slot2Sync, de informações recebidas das APIs do Google seguem a
[Política de Dados do Usuário dos Serviços de API do Google](https://developers.google.com/terms/api-services-user-data-policy),
incluindo os requisitos de Uso Limitado (Limited Use).

*Slot2Sync's use and transfer of information received from Google APIs to any other app will
adhere to the Google API Services User Data Policy, including the Limited Use requirements.*

## Outras conexões e relatos de erro

O aplicativo consulta o GitHub para verificar e baixar atualizações. Não há telemetria nem
ferramentas de análise de uso no aplicativo.

O arquivo de diagnóstico só é criado quando você pede, e fica no seu dispositivo até você
decidir enviá-lo. Ele contém configurações, a lista de arquivos sincronizados, conflitos,
pendências e o final do log, que pode incluir o seu e-mail e caminhos de pastas. Confira o
conteúdo antes de anexá-lo a um relato público.

## Revogar o acesso e apagar os dados

- **Desconectar no aplicativo** apaga os tokens guardados no dispositivo.
- **Revogar a permissão** é feito em
  [myaccount.google.com/permissions](https://myaccount.google.com/permissions).
- **Apagar os arquivos na nuvem** é feito por você, excluindo a pasta `Slot2Sync` no Google
  Drive.
- **Apagar os dados locais** (banco de dados, logs e backups) é feito excluindo a pasta de
  dados do Slot2Sync no dispositivo, que pode permanecer após a desinstalação.

Dúvidas e pedidos sobre dados podem ser enviados para
[contato@slot2sync.com](mailto:contato@slot2sync.com). Mudanças nesta política são publicadas
nesta página, com a nova data de vigência.

## Acesso mínimo ao Google Drive

O Slot2Sync usa o escopo `drive.file` do Google Drive, o que significa que ele **só
enxerga os arquivos que ele próprio cria**. Ele não tem acesso ao resto do seu Drive:
suas fotos, documentos ou qualquer outra pasta permanecem invisíveis para o app.

Se preferir não usar uma conta na nuvem, dá para escolher uma pasta local ou de rede
como armazenamento no lugar do Google Drive.

## Onde seus arquivos ficam guardados

Tudo que o Slot2Sync sincroniza fica organizado numa pasta dedicada, chamada
`Slot2Sync`, com uma subpasta por emulador:

```
Slot2Sync/
  PPSSPP/
    saves/
    savestates/
  PCSX2/
    saves/
    savestates/
```

## Onde suas credenciais ficam guardadas

O token de acesso à sua conta Google **nunca fica em texto plano** e nunca é enviado
para nenhum servidor além do próprio Google. No computador, ele fica no cofre de
credenciais nativo do sistema operacional (Windows Credential Manager, Keychain no
macOS, Secret Service no Linux). Na versão Android, em desenvolvimento, ele fica no
armazenamento privado do app, cifrado com uma chave do Android Keystore, e os dados do app
não entram no backup do aparelho: num aparelho novo, basta entrar na conta de novo.

O login com o Google acontece direto entre o app e o Google, sem nenhum servidor do
Slot2Sync no meio. O arquivo de diagnóstico que o app exporta para relatar bugs também não
inclui credenciais.

## O Slot2Sync nunca deleta seus arquivos

A sincronização é estritamente de adição e atualização. Nenhum arquivo é removido do
armazenamento remoto pelo app, em nenhuma circunstância. Quando um arquivo local é
substituído (por um download ou pela resolução de um conflito), a versão anterior é
guardada como backup neste dispositivo. Além dos próprios arquivos temporários, o app só
apaga cópias de backup locais, conforme os limites de **Configurações → Armazenamento**:
dias de retenção (30 por padrão; 0 guarda para sempre) e versões guardadas por arquivo (5
por padrão).
