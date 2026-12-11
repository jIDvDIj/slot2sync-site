# Privacidade e dados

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
