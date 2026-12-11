# Slot2Sync

O Slot2Sync é um aplicativo para computador que guarda automaticamente seus **saves e
savestates** de emuladores de retrogames no **Google Drive** (ou numa pasta local ou de
rede, se preferir). Você joga no PC de casa, depois abre o mesmo jogo no notebook e
continua de onde tinha parado, sem copiar arquivos na mão, sem pendrive, sem se
preocupar em perder progresso.

## Como ele pensa

1. **Seguro contra perda de dados.** O sync nunca deleta nada no armazenamento remoto.
   Conflito entre duas máquinas é resolvido dando a você a decisão final, não por
   sobrescrita silenciosa.
2. **Suas credenciais ficam só suas.** O Slot2Sync só enxerga os arquivos que ele mesmo
   cria no Drive. O token de acesso fica guardado no cofre de credenciais do seu sistema
   operacional e nunca é enviado a outro servidor além do provedor.
3. **Automático.** Depois de conectar a conta e apontar a pasta do emulador, a
   sincronização acontece sozinha nos momentos descritos em
   [Sincronização](sincronizacao.md).
4. **Resiliente a falhas.** Sem internet ou com o arquivo em uso, a operação vira uma
   pendência e é refeita na próxima sincronização, sem travar o app.

## Por onde começar

- [Instalação](instalacao.md)
- [Primeiros passos](primeiros-passos.md)
- [Emuladores suportados](emuladores-suportados.md)

Encontrou um bug ou quer sugerir algo? Abra uma
[issue no GitHub](https://github.com/jIDvDIj/slot2sync/issues). Encontrou uma
vulnerabilidade de segurança? Siga o processo de divulgação responsável descrito em
[`SECURITY.md`](https://github.com/jIDvDIj/slot2sync/blob/main/SECURITY.md); não abra
uma issue pública.
