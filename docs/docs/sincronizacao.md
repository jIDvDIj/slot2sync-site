# Sincronização

## Gatilhos automáticos

Cada gatilho pode ser ligado ou desligado individualmente em **Configurações →
Sincronização**:

| Gatilho | Quando dispara | Padrão |
| --- | --- | --- |
| Quando o Slot2Sync abrir | sincroniza tudo assim que o app inicia | ligado |
| Antes de um emulador abrir | baixa os saves mais recentes antes do jogo começar | ligado |
| Depois que um emulador fechar | envia o progresso novo | ligado |

Se você desligar todos os gatilhos automáticos, o botão **Sincronizar agora** continua
funcionando normalmente, assim como a sincronização de despedida disparada pelo item
**Quit** da bandeja.

Outros dois gatilhos não têm interruptor:

- **mudança de arquivo**: quando um save ou savestate muda no disco, o Slot2Sync espera
  alguns segundos sem novas escritas e envia a mudança. Com um emulador aberto, isso fica
  para quando ele fechar;
- **verificação periódica**: uma sincronização completa em segundo plano, a cada 60
  minutos por padrão, nunca com um emulador aberto. O intervalo fica em **Configurações →
  Sincronização** (de 0 a 1440 minutos; 0 desliga).

Na mesma tela dá para definir um limite de banda para envio e download, em KB/s (0 significa
ilimitado).

## Categorias

Na página de cada emulador, você escolhe quais categorias sincronizar,
individualmente:

- **saves**: os arquivos de save dos jogos e memory cards.
- **savestates**: os estados salvos criados pelo emulador.

Por padrão, as duas vêm ligadas. Ainda na página do emulador, dá para definir padrões
de arquivo a ignorar (por exemplo, `*.tmp` ou `cache/**`), que nunca sincronizam em
nenhuma direção.

## Como funciona por baixo

O Slot2Sync compara a data de modificação dos arquivos locais com a versão que ele
conhece do armazenamento remoto. Um arquivo cujo conteúdo não mudou, só a data, não é
transferido de novo.

- só o lado local mudou: envia para o remoto;
- só o remoto mudou: baixa para a máquina local;
- **os dois lados mudaram**: vira um [conflito](resolucao-de-conflitos.md), nunca uma
  sobrescrita silenciosa.

Na primeira sincronização de um arquivo que já existe dos dois lados com conteúdo
diferente, a versão remota vence, mas a cópia local é guardada antes como backup. Se a
versão remota veio de outro dispositivo, a decisão fica com você, como num conflito.

Antes de um download substituir um save local, a versão atual é arquivada neste
dispositivo. Os backups e as versões arquivadas aparecem em **Configurações →
Armazenamento → Histórico de backups**, onde dá para restaurar uma delas. Por padrão, o
Slot2Sync guarda até 5 versões por arquivo e apaga backups com mais de 30 dias ao abrir;
os dois limites são ajustáveis na mesma tela.

O Slot2Sync **nunca deleta arquivos no armazenamento remoto**, apenas adiciona e
atualiza.

## Sem internet ou arquivo em uso

Se a sincronização não puder acontecer (sem rede, ou o arquivo está sendo usado pelo
emulador naquele instante), o Slot2Sync guarda isso como uma pendência e tenta de novo
nas próximas sincronizações, com intervalos crescentes entre as tentativas, sem
interromper o uso do app. As pendências aparecem na página **Atividade** e na página do
emulador, com as opções **Tentar de novo** e **Priorizar**. Depois de muitas tentativas sem
sucesso, a pendência para de ser retentada até você pedir de novo.
