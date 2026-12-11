# Primeiros passos

## 1. Escolha onde guardar seus saves

Na tela inicial, escolha um provedor: hoje o **Google Drive** está disponível, e uma
**pasta local ou de rede** (num computador desktop) também é uma opção, sem precisar de
conta. Dropbox e OneDrive já aparecem na lista, mas ainda como "Em breve".

Se escolher Google Drive, você será levado à tela padrão de login do Google. O
Slot2Sync pede apenas o escopo mínimo (`drive.file`), o que significa que ele **só
enxerga os arquivos que ele mesmo cria** no seu Drive. O resto do seu Drive permanece
invisível para o app.

Se escolher uma pasta local ou de rede, informe o caminho (ou selecione pelo seletor de
pastas) e pronto: essa pasta passa a ser o destino da sincronização.

Em seguida, dê um nome para este dispositivo. Esse nome aparece ao lado de cada save
para identificar qual computador o alterou.

## 2. Aponte a pasta do seu emulador

Clique em **Adicionar emulador**. O Slot2Sync procura emuladores instalados neste
computador e lista os que encontrar em **Encontrados neste computador**; basta clicar em
**Adicionar** ao lado de um deles. Se o seu não aparecer (uma instalação portátil, por
exemplo), use **Escolher pasta** e selecione a pasta raiz do emulador: o Slot2Sync reconhece
qual emulador é a partir de arquivos e pastas característicos daquela instalação. Se ainda
assim ele não for reconhecido, dá para cadastrá-lo informando o nome e as pastas de saves e
savestates.

## 3. Sincronização automática

A partir daqui, o Slot2Sync fica rodando na bandeja do sistema (perto do relógio) e
sincroniza sozinho:

- ao abrir o Slot2Sync;
- ao abrir um emulador configurado (baixa os saves mais recentes antes do jogo começar);
- ao fechar um emulador configurado (envia o progresso novo);
- quando um save muda no disco, com o emulador já fechado;
- a cada hora, aproximadamente, numa verificação completa em segundo plano;
- ao sair do Slot2Sync pelo item **Quit** do menu da bandeja.

Veja todos os gatilhos e como ajustá-los em [Sincronização](sincronizacao.md).

## Fechar a janela não fecha o app

Fechar a janela principal só a esconde. O Slot2Sync continua rodando na bandeja para
poder sincronizar quando o emulador abrir ou fechar. Para sair de verdade, use o item
**Quit** no menu da bandeja (o menu da bandeja fica sempre em inglês).
