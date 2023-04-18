Há dois métodos muito importantes no funcionamento de uma API: GET e POST.

**Get:** O método pode ser gerado por um formulário _web_ e também por um _link_ em sua página HTML. Ele possui limite de capacidade e a URL só aceita _strings_. Logo, se você precisar passar arquivos, seu método é o POST.
 
O Get utiliza a própria URI (a gente chama de URL) para enviar dados ao servidor. Quando enviamos um formulário pelo método GET, o navegador pega as informações do formulário e coloca junto com a URI de onde o formulário será enviado e envia separando o endereço da URI dos dados do formulário por um "?".

Ao final da URL, colocamos o sinal "?" e utilizamos a combinação nome = valor separados pelo sinal &. Também podemos utilizar o formulário web com a propriedade _method_ "setada" como "get". Assim:
               
                  <form method = "get">

------------------------------------------------
**Post:** 

Nota: Esse método só pode ser gerado através de um formulário _web_ (ou através de _AJAX_), não dá para um link gerar o método post. Na verdade, até dá... com uso de _javascript_ podemos ler os campos, criar a URL e mandar tudo via AJAX, só que saímos do campo BackEnd e vamos para o front. 


Segurança: o método POST é mais seguro que o método GET? não, é tão inseguro quanto. O usuário não vê os dados na URL, mas isso não se traduz em mais segurança. 

