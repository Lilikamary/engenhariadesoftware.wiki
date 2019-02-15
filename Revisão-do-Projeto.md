
## -Descrição do processo de desenvolvimento, principais problemas e tomadas de decisão em relação ao projeto. 

Para o desenvolvimento do projeto utilizamos a metodologia ágil XP e para o gerenciamento de equipe utilizamos a Metodologia Scrum, sendo o trabalho dividido em iterações ou sprints, definindo os papéis de cada membro da Equipe e atribuindo as suas tarefas para cada sprint. Utilizamos alguns softwares como BrModelo para criação dos diagramas, Pencil na prototipação de telas e Astah profissional para caso de uso. Também foi utilizado o googleDrive para compartilhar arquivos e organizar o documentos do projeto. Na parte de documentação dividimos em partes o que foi pedido. Sendo desenvolvido nas ferramenta do Github (Wiki), além do googledocs para colaboração e revisão dos documentos.

Processos de desenvolvimento rápido de software são projetados para criar software útil rapidamente. Geralmente, eles são processos iterativos nos quais a especificação, o projeto, o desenvolvimento e o teste são intercalados. O software não é desenvolvido e disponibilizado integralmente, mas em uma série de incrementos e, cada incremento inclui uma nova funcionalidade do sistema (SOMMERVILLE, 2007). 

Com a utilização da metodologia ágil XP e Scrum no projeto é possível reduzir o prazo de entrega e permitir um melhor acompanhamento das atividades realizadas pela equipe. Nosso projeto foi desenvolvido com vários segmentos ou série de incrementos, afim de entregar as funcionalidades, após teste intercalados. 

Para Beck (2008), a XP é uma maneira leve, eficiente, de baixo risco, flexível, previsível, científica e divertida de desenvolver software. Tem, como principais diferenças em relação às outras metodologias, o feedback contínuo, derivado dos ciclos curtos e a abordagem Incremental de planejamento, que gera rapidamente um plano geral que vai evoluir com o decorrer do projeto. 

No decorrer do projeto foi encontrada muitas dificuldade para seguir a linha da metodologia XP, mas devido ao curto prazo para o seu desenvolvimento foi possível observar e entender a importância destas metodologias na aplicação neste projeto. 

O Scrum fornece uma maneira para que as equipes trabalhem juntas para desenvolver um produto. O desenvolvimento de produtos, utilizando Scrum, ocorre em pequenos pedaços, com cada peça sobre peças criadas anteriormente. A construção de uma peça pequena de cada vez estimula a criatividade e permite que as equipes correspondam ao feedback e mudança, para construir exatamente e somente o que é necessário (SCRUM.ORG, 2015). 

Com a metodologia Scrum inserida no projeto tornou mais fácil o gerenciamento e cronograma das atividades a serem desenvolvidas e quais membro da equipe iria realizar, tendo transparência do andamento do projeto e para melhor envolvimento da equipe, através das reuniões, o entendimento dos processos por toda equipe e tornando a sua execução mais participativa. A Equipe teve dificuldade no inicio de entender o modelo, após alguns testes e estudos foi capaz de manusear a ferramenta do GitHub como apoio da metodologia.

O desenvolvimento da aplicação começou com a determinação de qual IDE, linguagem, banco de dados, sempre respeitando os requisitos do cliente.

Desenvolvimento foi utilizada a Linguagem programação Java e hospedagem no servidor do Instituto Federal de Mato Grosso, atendendo os requisitos do usuários, através das users store e os backlogs, com a prototipação de telas, implementando as funcionalidades do sistema e realizando testes de BDD e TDD até a entrega dos artefatos.

Tivemos diversas reuniões com registros de ata para decidir, ver pendências e ter um acompanhamento do projeto, foi feito uma documentação (post mortem) ao final de cada sprints com resumo do que foi feito e o seria planejamento para o próximo. Definimos o que seria incluídos no final de cada sprint até o seu término do projeto.

No desenvolvimento do projeto foi utilizada a ferramenta Netbeans como IDE, bem como JSF e banco de dados Postgresql.  A escolha do Netbeans devido sua facilidade no desenvolvimento.
Porém apesar disto, verificou-se que a alteração do código gerado pela ferramenta causava algumas inconsistências e isto fez com que o desenvolvimento atrasasse.

Como o membro escolhido para fazer o desenvolvimento, tinha capacitação inicial em JSF e Postgresql utilizando Eclipse, mudou-se a ferramenta justamente para se ter maior agilidade e reaproveitamento de aplicações utilizadas nas capacitações realizadas.

Baseado nas capacitações feitas, foi utilizado as aplicações utilizadas nas capacitações (capacitação feita em 2014/2015 na TDS Tecnologia em Cuiabá-MT) e feita a reutilização das classes bases para construção das Classes de Entidade, Service, DAO, Bean e as janelas apresentadas no formato XHTML utilizando PrimeFaces. A reutilização auxilia na confecção das janelas (utilização de template para construção das janelas) e as estruturas das classes, tornou mais ágil o desenvolvimento, visto que a base das classes ficam a mesma, alterando apenas os objetos que serão trabalhados.

Uma dos grandes problemas foi acertar a versão das bibliotecas, visto que devido a incompatibilidade entre as ferramentas utilizadas - principalmente relacionada a versão do JAVA, que ocasionou um refazimento do projeto de forma demasiada. Quando se acertava o versionamento das bibliotecas do JSF, ocorria a incompatibilidade com as bibliotecas do Hibernate.


Com auxílio de outros desenvolvedores, tutoriais e vídeo-aulas, conseguiu chegar a uma configuração que o projeto finalmente conseguiu sair do papel.

Durante o início do projeto tivemos dificuldade como seria o na prática a Metodologia Scrum, tivemos que estudar e analisar, logo iniciamos definindo os papeis de cada membro da equipe por afinidade e conhecimento. Após isso, tivemos problema como seria o andamento das nossas reuniões, após alguns testes com algumas ferramenta de videoconferência, por questões de conectividade não deu certo, decidimos então realizar as reuniões via whatsapp, através da participação dos membros por meio de envio de áudio, textos e outros. 

Tivemos o uso do GitHub para compartilhar com os membros informações e desenvolvimento do projeto, no qual também fizemos um estudo da ferramenta para sua utilização. Erramos em alguns processo no inicio da sua utilização, mas logo começamos a entender o seu funcionamento. 

No desenvolvimento dos documentos começamos a utilizar word e enviando arquivos para github, mas vimos a necessidade de realizar alterações nestes documentos e logo utilizamos o wiki para realizar a documentação, as revisões e leitura dos arquivos. 

Na abertura e fechamento dos issues, além das atribuição, classificação foram no inicio difícil de entender o seu uso, mas em seguida fizemos todo processo por ele, após entender o seu uso.



## -Atribuição das atividades e técnicas de gerenciamento, monitoramento e controle.

Como atividade foi atribuídas conforme a experiencia, conhecimento do membro da equipe, tivemos um grupo responsável pela documentação, implementações e uma pessoa na programação do sistema. Documentação foi divididas em partes, que pode ser observada pela rastreabilidade do GitHub, assim como programação foi também separadas em etapas e criados os sprints dentro do modelo Scrum. 

O Gerenciamento, Monitoramento e controle foi feito o gerenciamento (Git Hub- Kan ban), onde pode realizar a organização do projeto e desenvolvimento por etapas: o DO que seria o que tinha que fazer, o DOING o que estaria fazendo e o DONE o que foi finalizado ou concluído. Também criamos abas com backlogs, e o que seria entregue no final do sprint. 

BECK, K. (2008) Programação Extrema (XP) Explicada. Porto Alegre: Bookman. 

SCRUM.ORG. (2015) What is Scrum? Disponível em: <https://www.scrum.org> Acessado 5 de Fevereiro de 2019. 

SOMMERVILLE, I. (2007) Engenharia de Software. 8. ed. São Paulo: Pearson Addison Wesley. 
