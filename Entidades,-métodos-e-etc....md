*/ Para melhor admissão do conteúdo listado aqui, recomendo dar uma lida sobre orientação à objetos. */

   Falando de entidades, elas são iguais a você cuidar de um objeto que represente alguma coisa que o usuário está trabalhando. Por exemplo, em um determinado projeto em que trabalhei, se houvesse um cadastro de usuários, precisariamos de uma entidade que represente o usuário. Nesse caso seria o código, o ID, alguma coisa que identifique que se trata de um usuário. Teriamos uma classe que representa esse usuário. Essa classe nada mais é do que uma entidade.

Para aquele projeto, criaram vários mini projetinhos dentro de uma solução. Pequenos projetos que são necessários para que aquela solução em específico funcione. Visando melhor entendimento, tratarei a solução em questão como uma biblioteca que será consultada por diversas outras equipes que trabalharam comigo. 

A estrutura daquele projeto era basicamente essa daqui:

> Solution DCK.Api.Contratos (ela é composta de 14 mini projetos)
> Domain (era um dos mini projetos)
> Entity (era a pasta destinada para as entidades do mini projeto 'Domain')

***Dentro da pasta Entity há as entidades que fazem parte do projeto, e há algumas pastas com os seguintes nomes:
Acumulo, Api, Authorize, Email, Graficos, Orquestrador, Premio, Relatorios, RelatorioSubledger***

Dentro dos arquivos não há nada muito complexo, apenas as declarações dos objetos dentro do projeto.
Ex:

public DateTime DataInicioVigenciaFaixa {get; set;} onde: DataInicioVigenciaFaixa possui um get, um set, é pública e é do tipo DateTime. 

Minha tarefa é criar e validar uma entidade dentro do projeto 'Entitiy'

A melhor forma de fazer isso era agrupar todos os argumentos dentro de um único objeto. 
Precisavamos criar uma entidade que representava o excel importado. Não iriamos trabalhar como um arquivo qualquer e gravar todos os valores contidos nesse excel dentro de uma entidade e ai sim trabalhar com esses dados. (essa parte era de um membro da equipe).
Depois da entidade criada (criação da classe com todos os seus atributos) deverá ser feita a validação são os valores esperados (uma quantidade que não deve retornar zero, por exemplo) - minha parte

Dicas:

> Para fazer a validação, deve-se testar as condições do código, seja por estruturas condicionais ou verificando a lógica
> O projeto de pagamento de perito pertencia ao time de IDP, e por isso ele deveria ser feito completamente em inglês.

Sintaxes:
para retornar um exception:
'throw new nomedavariavelException();'

jogando isso numa estrutura condicional

if (group.Code <= 0){
    throw new CodeGroupNullException();
}

Quando lançar uma Exception?
r: Quando você precisar indicar que ocorreu um erro em uma determinada situação que não pode ser tratado no nível de código atual. 

Sintaxe de exemplo:
{
    throw new ArgumentNullException ("Valor", "Valor do parâmetro não pode ser null"). Aqui está com texto, mas no projeto que fiz parte não era necessário escrever uma mensagem desse tipo. 
}

Sobre Throw:

Geralmente essa expressão é usada com um bloco try/catch/finally. Métodos Public e Protected devem lançar excessões sempre que eles não puderem concluir suas funções pretendidas. 

