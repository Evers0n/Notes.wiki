Amazon SQS é um serviço web responsável por disponibilizar filas de mensagens entre aplicações. 

Ele funciona por meio de filas, e tem tipos diferentes de filas. Vamos a elas:

Fila padrão:
Esse é o tipo predefinido pela Amazon entre as filas oferecidas. Elas permitem que o usuário tenha uma quantidade praticamente ilimitada de transações por segundo e garantem a entrega de uma mensagem pelo menos uma vez. Ocasionalmente (culpa da arquitetura altamente distribuida), mais de uma cópia de mensagem pode ser entregue fora de ordem. De toda forma, filas padrão oferecem a melhor ordenação possível, o que garante a entrega das mensagens na mesma ordem em que foram enviadas.

Filas FIFO (não fifa):
First In, First Out ou FIFO, é um tipo de fila que complementa a fila padrão. Os recursos mais importantes desse tipo de fila são a entrega FIFO e o processamento exatamente uma vez: a ordem em que as mensagens são enviadas e recebidas é preservada com rigor e uma mensagem é entregue uma vez e permanece disponível até que seja processada e exlcuida pelo cliente.
- Duplicatas não são inseridas na fila
- Filas FIFO são compativeis com grupos de mensagens que permitem vários fluxos ordenados dentro de uma úica fila
- Filas FIFO estão limitadas a 300 transactions per second, por ação de API
- Filas FIFO tem os mesmos recursos das filas padrão.


E pra trampar com o SQS?
Ele pode ser acessado através do AWS Management Console, que oferece aos usuários uma interface meio que no modo ~vai Brasil~ apontar-e-clicar.

Solicitações de fila:
O SQS emprega uma interface simples que é fácil de usar e altamente flexível. As seguintes solicitações são fornecidas:
- SendMessage: para enviar mensagens a uma fila específica
- RecieveMessage: para retornar uma ou mais mensagens de uma fila específica
- DeleteMessage: para remover uma mensagem recebida anteriormente de uma fila específica
- ChangeMessageVisibility: para alterar o tempo de espera de visibilidade da mensagem recebida anteriormente

Operações de mensagens em lote:
- SendMessageBatch: para enviar várias mensagens a uma fila específica
- DeleteMessageBatch: para remover VÁRIAS mensagens recebidas previamente de uma fila específica
- ChangeMessageVisibilityBatch: para alterar o tempo de espera de visibilidade de VÁRIAS mensagens recebidas anteriormente.

Gerenciamento básico de filas:
- CreateQueue: para criar filas para uso com a conta da AWS
- ListQueue: para listar as filas existentes
- DeleteQueue: para excluir uma das suas filas
- PurgeQueue: para excluir TODAS as mensagens em uma fila
