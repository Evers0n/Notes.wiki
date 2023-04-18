**Como funciona o Worker ASP .NET?**

Usa-se como requisição HTTP e retornam uma resposta em um formato específico, como por exemplo JSON ou outro formato, dependendo da escolha do programador.

Nota: JSON é o padrão de retorno.

----------------------------------
**Por que mockar qualquer coisa?**

_Mockup_, ou simplesmente mockar, em geral significa criar um modelo ou "Maquete". Em termos de programação tem a ver com simular código. Você pode simular a criação de uma API e testar seu código e seus outros códigos e não precisará subir uma API inteira somente para isso. Em resumo: você _mocka_ quando deseja testar algo. 

Nota: no xUnit, o mock é feito no _arrange_. Há um método chamado _Mock_ em C#.

---------------------------------

**API Restful, o que é?**

É uma interface que dois sistemas de computador usam para trocar informações de forma segura pela internet. A maioria das aplicações de negócios inteiras e de terceiros para executar várias tarefas. 

Vamos a um exemplo prático:
Para gerar contracheques mensais, seu sistema interno de contas precisa compartilhar dados com o sistema bancário de seu cliente para automatizar o faturamento e se comunicar com uma aplicação interna de planilha de horas e ai que entram as _API's Restful_. Elas suportam essa troca de informações porque seguem padrões de comunicação de software seguros confiáveis e eficientes. 

---------------------------------
**API Restful, como funciona?**

A função básica de uma API Restful é a mesma de navegar na internet. O cliente entra em contato com o servidor usando a API quando requer um recurso. 
Podemos dividir em etapas o funcionamento de uma API Restful:

- O cliente envia uma solicitação ao servidor, seguindo a documentação da API para formatar a solicitação de modo que o servidor entenda.
- O servidor autentica o cliente e confirma que o cliente tem o direito de fazer essa solicitação.
- O servidor recebe a solicitação e a processa internamente.
- O servidor retorna uma resposta ao cliente: Essa resposta contém informações que indicam ao cliente se a solicitação foi bem sucedida. Ela também inclui informações solicitadas pelo cliente.

--------------------------------
**Respostas da API em códigos numerados**

A linha de status contém um código de status de três dígitos que comunica o sucesso ou a falha da solicitação. Por exemplo: Os códigos 200 "e alguma coisa" indicam êxito, os 400 ou 500 "e alguma coisa" indicam erro e os 300 e "alguma coisa" indicam redirecionamento de URL.

**Os status mais comuns:**
200: resposta genérica de êxito,
201: Resposta do método POST (êxito),
400: solicitação incorreta que o servidor não pode processar,
404: recurso não encontrado (_esse é famoso_)
