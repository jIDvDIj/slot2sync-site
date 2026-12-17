# Solução de problemas

## O Windows bloqueou o instalador (SmartScreen)

Normal para aplicativos de desenvolvedores independentes sem certificado de assinatura
de código pago. Clique em **Mais informações → Executar assim mesmo**. O código-fonte é
público: veja o [repositório no GitHub](https://github.com/jIDvDIj/slot2sync) se quiser
conferir o que está sendo instalado.

## O Slot2Sync não detectou meu emulador

No computador, a tela **Adicionar emulador** mostra o caminho de cada instalação encontrada,
mesmo sem saves. Se houver mais de uma, escolha a que você usa. Se a pasta não for encontrada,
use **Escolher pasta**.

Confirme que apontou para a **pasta raiz** do emulador (a pasta onde ele guarda os dados,
como a pasta `PPSSPP` em Documentos), não uma subpasta de saves. Se ainda assim ele não for
reconhecido, o próprio Slot2Sync oferece cadastrá-lo informando o nome e as pastas de saves
e savestates. Se o emulador estiver instalado corretamente e não for detectado,
[abra uma issue](https://github.com/jIDvDIj/slot2sync/issues) informando o
emulador, a versão e o sistema operacional.

## Meu save não sincronizou

1. Confira se o gatilho relevante está ligado em **Configurações → Sincronização** (veja
   [Sincronização](sincronizacao.md#gatilhos-automaticos)).
2. Confira a página **Conflitos**: enquanto houver um
   [conflito pendente](resolucao-de-conflitos.md) num emulador, a sincronização dele fica
   pausada, inclusive a manual.
3. Confira, também na página do emulador, se a categoria daquele arquivo (saves ou
   savestates) está ligada e se ele não bate com um padrão a ignorar.
4. Sem internet? A sincronização vira uma pendência, visível na página **Atividade**, e
   é retomada automaticamente assim que a conexão voltar.

## Fechei a janela e o app "desapareceu"

Ele não fechou: fechar a janela só a esconde, para o Slot2Sync continuar rodando na
bandeja do sistema e sincronizando quando o emulador abrir ou fechar. Procure o ícone
perto do relógio do Windows. Para sair de verdade, use **Quit** no menu da bandeja.

## Nenhuma dessas resolveu

No computador, em **Configurações → Armazenamento → Diagnóstico**, **Exportar diagnóstico** gera um arquivo
`.zip` na pasta Downloads com as configurações, o estado da sincronização e o final do log de
hoje. Credenciais não entram nesse arquivo. Anexe-o à issue.

[Abra uma issue no GitHub](https://github.com/jIDvDIj/slot2sync/issues) descrevendo o
problema, com a versão do Slot2Sync e do sistema operacional. Se for uma vulnerabilidade
de segurança, siga o processo de divulgação responsável em
[`SECURITY.md`](https://github.com/jIDvDIj/slot2sync/blob/main/SECURITY.md) em vez de
abrir uma issue pública.
