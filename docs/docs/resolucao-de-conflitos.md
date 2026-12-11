# Resolução de conflitos

## Quando acontece

Um conflito acontece quando **o mesmo arquivo mudou nos dois lados**, na máquina local
e no armazenamento remoto, desde a última sincronização. É o caso, por exemplo, de
jogar a mesma partida em dois computadores sem sincronizar entre uma sessão e outra.

Também vira conflito a primeira sincronização de um arquivo que já existe dos dois lados com
conteúdo diferente, quando a versão remota foi enviada por outro dispositivo: são dois
progressos independentes, e o Slot2Sync não escolhe entre eles.

O Slot2Sync nunca decide sozinho nesse caso: ele pausa a sincronização **daquele
emulador específico** e avisa você por notificação nativa. Os demais emuladores, sem
conflito, continuam sincronizando normalmente.

## Como resolver

Os conflitos ficam na página **Conflitos**. No computador, ela está na barra lateral, com a
contagem de arquivos pendentes ao lado. A página **Atividade** também leva até ela pelo botão
**Resolver**, e a página de um emulador com conflito mostra um aviso com o botão **Resolver
conflitos**, que abre a página já filtrada por aquele emulador.

Para cada arquivo, você vê os dois lados, este dispositivo e o armazenamento remoto, com
data, tamanho e nome do dispositivo de origem, e escolhe:

- **Deste dispositivo**: a versão deste dispositivo é enviada por cima da remota;
- **Do remoto**: a versão remota é baixada por cima da local;
- **Depois**: o arquivo continua em conflito.

Também dá para escolher em massa: **Selecionar** marca arquivos específicos, e os botões
**Receber todos do remoto** e **Manter todos deste dispositivo** valem para os selecionados
ou, sem seleção, para todos os que estão na lista. As escolhas só valem depois de **Aplicar**,
que pede confirmação. Se você sair da página antes de aplicar, o Slot2Sync avisa que as
escolhas vão se perder.

Nos dois casos, a versão substituída, local ou remota, fica guardada como backup neste
dispositivo, então nada se perde. Os backups aparecem em **Configurações → Armazenamento →
Histórico de backups**. Quando o conflito foi detectado, uma cópia da versão local também foi
guardada; no computador, ela pode ser aberta pelo botão **Mostrar cópia local**, em
**Detalhes**.

Se um arquivo mudar de novo depois que a lista foi carregada, ele fica de fora da aplicação e
o Slot2Sync pede que você confira as versões outra vez. Se um arquivo não puder ser resolvido
(por exemplo, sem conexão), a escolha dele continua marcada para tentar de novo.

Quando não sobra conflito naquele emulador, a sincronização dele volta automaticamente.
