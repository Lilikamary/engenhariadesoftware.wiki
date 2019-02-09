### Especificações de casos de uso 

###  User Store - Locação

![](https://github.com/Lilikamary/engenhariadesoftware/blob/master/wiki-imagens/backloglocacao.png)
- Locação de Itens (Filmes)

![](https://github.com/Lilikamary/engenhariadesoftware/blob/master/wiki-imagens/locacao.png)

Nome da Use Case: Busca Item<br>
Ator: Atendente<br>
Descrição: Durante a locação o cliente poderá solicitar a busca de um item.<br>
Cenário: <br>
- O cliente informa o Filme que deseja locar;<br>
- O atendente realiza a busca pelo Item (Dvd, Blu-ray) do filme disponível;<br>
- O atendente após achar o Item daquele filme poderá realizar a inclusão. <br>

Nome da Use Case: Incluir Item<br>
Ator: atendente<br>
Descrição: Durante a locação o cliente poderá solicitar a inclusão de item.<br>
Cenário: <br>
- O Cliente informa qual filme deseja locar;<br>
- O atendente realiza a busca pelo item daquele filme escolhido, e incluir caso esteja disponível;<br>
- O atendente poderá incluir mais de um item, caso o cliente deseje;<br>
- O atendente, após inclusão, poderá finalizar a locação<br>

Nome da Use Case: Alterar Item<br>
Ator: atendente<br>
Descrição: Durante a locação o cliente poderá realizar alteração de itens.<br>
Cenário: <br>
- O Cliente informa qual filme deseja alterar;<br>
- O atendente realiza a busca pelo item daquele filme escolhido, e realizar alteração;<br>
- O atendente, após alteração, poderá finalizar a locação<br>

Nome da Use Case: Excluir Item<br>
Ator: atendente<br>
Descrição: Durante a locação o cliente poderá solicitar a exclusão de um ou mais itens.<br>
Cenário: <br>
- O atendente poderá realizar a buscar ou selecionar o item ou itens do filme que o cliente deseja excluir<.br>

### User Store - Devolução

![](https://github.com/Lilikamary/engenhariadesoftware/blob/master/wiki-imagens/backlogdevolucao.png)

- Devolução de Itens (Filmes)

![](https://github.com/Lilikamary/engenhariadesoftware/blob/master/wiki-imagens/devolucao.png)

Nome da Use Case: Devolução Item ou itens<br>
Ator: atendente<br>
Descrição: O atendente poderá realizar a devolução do item ou itens<br>
Cenário: <br>
- O Cliente devolve o item ou itens;<br>
- O atendente realiza a busca da locação feita pelo cliente;<br>
- O atendente após localizar ou buscar, verifica se existe algum atraso, caso sim, solicita o cliente efetuar pagamento pelo atraso, caso contrário, o atendente dar baixa nos itens e finaliza a devolução.

### Segue abaixo os diagramas para apoiar o projeto:

### DER

Modelo Entidade Relacionamento
O Modelo Entidade Relacionamento (também chamado Modelo ER, ou simplesmente MER), como o nome sugere, é um modelo conceitual utilizado na Engenharia de Software para descrever os objetos (entidades) envolvidos em um domínio de negócios, com suas características (atributos) e como elas se relacionam entre si (relacionamentos)(RODRIGUES,2014).

Segue abaixo o DER do sistema de Vídeo Locadora Imperial:

![](https://github.com/Lilikamary/engenhariadesoftware/blob/master/Diagramas%20Banco%20de%20Dados/DER%20(2).png)

### Diagrama Lógico

Compreende uma descrição das estruturas que serão armazenadas no banco e que resulta numa representação gráfica dos dados de uma maneira lógica, inclusive nomeando os componentes e ações que exercem uns sobre os outros(LOPES,2012).

Segue abaixo o diagrama lógico do sistema de Vídeo Locadora Imperial:

![](https://github.com/Lilikamary/engenhariadesoftware/blob/master/Diagramas%20Banco%20de%20Dados/Diagrama_logico.png)

## Referências Bibliográficas 

RODRIGUES, Joel Modelo Entidade Relacionamento (MER) e Diagrama Entidade-Relacionamento (DER). 2014. Disponível em: https://www.devmedia.com.br/modelo-entidade-relacionamento-mer-e-diagrama-entidade-relacionamento-der/14332> Acesso em: 05/02/2019


LOPES, Abraão. Modelo Conceitual, Lógico e Físico,
Entidade-Relacionamento. 2012 Disponível em: <http://docente.ifrn.edu.br/abrahaolopes/semestre-2012.1/4.401.1m-banco-de-dados/slides-modelo-conceitual-fisico-logico-er> Acesso em: 05/02/2019