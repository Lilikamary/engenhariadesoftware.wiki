## -Visão e instruções de implantação do sistema.

![](https://github.com/Lilikamary/engenhariadesoftware/blob/master/wiki-imagens/codigos.png)

O projeto da Vídeo Locadora Imperial foi implantado em um servidor localizado no do Instituto Federal Mato Grosso, com disponibilidade web 24 horas, com o código fonte foi armazenado no github e no servidor web, sendo compostos por diversos arquivos  e diretórios.  Sendo observados na implantação alguns requisitos como disponibilidade, o seu desempenho, além da escabilidade e confiabilidade.

## -Um release notes com os erros, falhas e etc.

Durante o desenvolvimento do projeto foram encontrados erros, incompatibilidades e dificuldades,sendo descritas logo em seguida: erro de persistência de relacionamento, servidor não realizando inserção no banco que para consertar teve que ser ajustada a versão e a senha para parar com os problemas do banco.

Alguns códigos gerado pela ferramenta Netbeans causava inconsistências, assim foi feito os ajustes para corrigir.  Dificuldade também em acertar versão das bibliotecas para não haver incompatibilidade entre as ferramentas.

Devido o grande desgaste, foi feito uma consulta com outros desenvolvedores (Thiago e Raimundo Fagner e o professor da disciplina - Vinícius Garcia) e foi feita a alteração  da estrutura do projeto e resolveu-se não se utilizar mais o Hibernate e utilizar JDBC para persistência no banco. Além da aplicação utilizada na capacitação, foi utilizado o Maven para controle de dependências.

Não foi utilizado o Heroku, como pretendido anteriormente, devido ainda a incompatibilidade de bibliotecas, que ao fazer o build da aplicação no eclipse, ainda há problemas de compatibilidade de versionamento do JAVA.



## - Site onde ele está implantado 

http://svnproen.ifmt.edu.br:80/vimperial/

## -vídeo de demonstração promovendo o produto (youtube).

Segue Link para assistir o vídeo demonstrativo: https://youtu.be/QgAAKYpXJVQ (modelo)