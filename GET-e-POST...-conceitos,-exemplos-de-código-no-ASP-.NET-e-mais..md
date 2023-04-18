Há dois métodos muito importantes no funcionamento de uma API: GET e POST.

**Get:** O método pode ser gerado por um formulário _web_ e também por um _link_ em sua página HTML. Ele possui limite de capacidade e a URL só aceita _strings_. Logo, se você precisar passar arquivos, seu método é o POST.
 
O Get utiliza a própria URI (a gente chama de URL) para enviar dados ao servidor. Quando enviamos um formulário pelo método GET, o navegador pega as informações do formulário e coloca junto com a URI de onde o formulário será enviado e envia separando o endereço da URI dos dados do formulário por um "?".

Ao final da URL, colocamos o sinal "?" e utilizamos a combinação nome = valor separados pelo sinal &. Também podemos utilizar o formulário web com a propriedade _method_ "setada" como "get". Assim:
               
                  <form method = "get">

------------------------------------------------
**Post:** 

  O método post é o mais comum quando há algum tipo de interação do usuário. Usando formulários como exemplo, os dados são enviados ao servidor por meio de um método POST. Isso ocorre devido à natureza do método: diferentemente do Get, o Post possui um corpo (_body_). Esse corpo da requisição contém os dados que então são lidos e operados pelo servidor.
 É importante citar que o _POST_ é um método genérico: significa, basicamente, que o cliente está enviando informações para o servidor. O que o servidor fará com essas informações fica a critério dele, embora em geral, o Post seja indicado para a criação de registros.

No caso do MVC, o método _POST_ precisa da anotação [HttpPost]. É essa anotação que vai informar ao Controller que se trata desse método HTTP. Outro ponto importante que podemos notar é que os métodos Post e Get podem ter o mesmo nome, desde que possuam assinaturas diferentes (Olhe o código abaixo). Anteriormente, vimos o método Get para a _view_ de edição. Agora, temos o Post, recebendo a entidade com os dados que o cliente inseriu.

O código:

                [HttpPost]
                public ActionResult Edit(Entity entity)




**Nota**: O método Post só pode ser gerado através de um formulário _web_ (ou através de _AJAX_), não dá para um link gerar o método post. Na verdade, até dá... com uso de _javascript_ podemos ler os campos, criar a URL e mandar tudo via AJAX, só que saímos do campo BackEnd e vamos para o front. 


**Segurança**: o método POST é mais seguro que o método GET? não, é tão inseguro quanto. O usuário não vê os dados na URL, mas isso não se traduz em mais segurança. 



