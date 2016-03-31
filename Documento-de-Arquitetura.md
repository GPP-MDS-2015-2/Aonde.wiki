# Documento de Arquitetura de Software

## Histórico da Revisão

|Data|Versão|Descrição|Autor|
|----|------|--------|------|
|12/09/15|0.1|Representação da arquitetura|Marcelo Ferreira|
|13/09/15|0.2|Visão de caso de uso|Arthur Lacerda, Artur Bersan, Eduardo Nunes, João Busche, Marcelo Ferreira, Matheus Miranda|
|29/08/15|0.3|Visão lógica|João Busche, Marcelo Ferreira, Matheus Miranda|
|03/09/15|1.0|Revisão do documento|Attany Nathaly, Marcelo Ferreira|
|26/09/15|1.1|Revisão do documento: Diagrama de caso de uso atualizado|Attany Nathaly|
|28/09/15|1.2|Revisão do documento: Diagramas de classe atualizados|Arthur Lacerda, Artur Bersan, Marcelo Ferreira, Matheus Miranda|
|01/10/15|1.3|Revisão do documento: Diagrama de classes, visão lógica|Arthur Lacerda, Marcelo Ferreira|

# 1. Introdução
## 1.1 Finalidade
Este documento apresenta uma visão geral abrangente da arquitetura do sistema e utiliza uma série de visões arquiteturais diferentes para ilustrar os diversos aspectos do sistema. Sua intenção é capturar e transmitir as decisões significativas do ponto de vista da arquitetura que foram tomadas em relação ao projeto.

## 1.2 Escopo
O aplicativo web Aondê terá seu desenvolvimento inteiramente baseado na arquitetura proposta neste documento, que conterá sua representação e visões. Este documento visa manter um padrão, com a finalidade de prevenir conflitos e servir de base para a construção do código.

## 1.3 Visão Geral
Este documento será apresentado da seguinte forma:
* Introdução
* Representação da Arquitetura
* Metas e Restrições de Arquitetura
* Visão de Casos de Uso
* Visão Lógica


# 2. Representação da Arquitetura

O padrão de arquitetura utilizado neste projeto foi o Model-View-Controller (MVC). Este modelo divide o sistema em diferentes camadas sobrepostas, de forma que o usuário só terá interação com a camada View.

**Model:** Esta camada representa os dados abstraídos do problema e possibilita o acesso a eles: leitura, escrita e validação, assim como pode implementar alguma regra de negócio.

**View:** Camada responsável por exibir as informações, uma interface gráfica de interação com usuário, na qual não tem acesso aos códigos fontes da aplicação.

**Controller:** Camada intermediária responsável por controlar o fluxo de informações entre as demais camadas. Ela controla a lógica em torno do Model, processa as requisições e transmite as respostas que foi processado para a camada View.

Representação da arquitetura<br>
![](http://lappis.unb.br/redmine/attachments/download/2843/imagem.png)

# 3. Metas e Restrições de Arquitetura

As restrições de arquitetura para a implementação desta aplicação são:

* A linguagem de programação utilizada Ruby v2.2.1p85 com utilização do framework Rails v4.2.3
* Será utilizada uma base de dados relacional, MySQL para desenvolvimento, teste e produção
* Necessário conexão com a internet para o acesso, por ser uma aplicação web
* Aplicação disponível 24 horas por dia
* Utilização de uma Application Programming Interface (API) orçamentaria externa, que necessita estar online

O framework Rails é uma aplicação para desenvolvimento web, desenhada para que os projetos sejam elaborados facilmente, ou seja, que o programador escreva menos linhas de código para realizar as mesmas tarefas que outras linguagens fazem. O framework realiza a organização dos pacotes do projeto no padrão da arquitetura MVC, ele define a melhor forma de executar certas atividades, para que o desenvolvedor não tenha necessidade de preocupar-se com as configurações minuciosas do ambiente de desenvolvimento, produção e teste.

# 4. Visão de Casos de Uso

## 4.1 Atores
### 4.1.1 Contribuinte brasileiro
Este ator representa o usuário base do sistema que poderá utilizar todas as funcionalidades disponibilizadas pela aplicação.
### 4.1.2 Sistema orçamentário
É uma API que disponibiliza os dados sobre os orçamentos destinados aos órgãos públicos brasileiros.
## 4.2 Casos de uso
Foram priorizados três casos de uso para serem implementados e entregues na primeira Release. Estes foram selecionados com a intenção de disponibilizar ao usuário um pacote de funcionalidades significativas e coerentes na primeira entrega.


Segue uma breve descrição para os casos de uso priorizados.

### 4.2.1 Listar órgãos
Este caso é definido como a funcionalidade que permite apresentar ao contribuinte brasileiro uma lista dos órgãos públicos com algumas informações. O usuário poderá também alterar a forma de ordenação da lista, de acordo com o parâmetro que este escolher.

### 4.2.2 Visualizar Gastos do órgão
Este caso de uso é definido como a funcionalidade que permite ao contribuinte brasileiro, visualizar os gastos de um órgão público, com a possibilidade de selecionar um período de tempo específico para a exibição dos dados escolhidos pelo usuário. E isto possibilita acessar as informações dos programas, tipos de gastos e empresas do órgão público. e

### 4.2.3 Compartilhar informações via Facebook
Este caso de uso é definido como a funcionalidade que permite ao contribuinte brasileiro, compartilhar informações sobre cada órgão público. Este compartilhamento permite interação com outras pessoas via Facebook.

## 4.3 Diagrama de caso de uso
![](http://lappis.unb.br/redmine/attachments/download/2757/UC_OMG_V0.8.png)
# 5. Visão Lógica

## 5.1 Visão Geral
Neste projeto, para o desenvolvimento, é utilizado o Ruby on Rails. Este framework gera um tipo caracteristico de arquitetura e organização de pastas.
![](http://lappis.unb.br/redmine/attachments/download/2484/imagem2.png)
Dentro do pacote app, é possível notar que é empregado o padrão MVC, sendo utilizados os pacotes model, view e controller. O pacote model, é composto pelas classes que possuem a função de modelagem dos dados. No pacote view, é onde estão as classes principais de interação com o usuário. Já no pacote controller, estão as classes que controlam o funcionamento geral da aplicação, como aplicação de regras de negócio, interação entre as classes da view e da model.

* No pacote db, estão os pacotes e classes que possuem a função de criar as tabelas do banco de dados da aplicação. No pacote migrate estão as classes que funcionam como um modelo para as tabelas de armazenamento de informações.

* O pacote tests, contém um conjunto de classes para realizar testes unitários das classes do pacote controller, e garantir que estas cumprem o objetivo para que foram codificadas.

* O pacote config contém os arquivos responsáveis por configurar aspectos relevantes da aplicação nos seus diferentes estágios: produção, teste e desenvolvimento.

## 5.2 Pacote app
Pacote responsável por todo código da aplicação, é composta pelos principais pacotes abaixo:

### 5.2.1 Model
**Descrição:** Pacote que contém as classes responsáveis pelo controle de dados, responsável pela obtenção de dados e pela sua conversão. Inicialmente a model aparenta apenas ser as camadas de interação com o bancos de dados, porém eles representam os principais conceitos da implementação. No Rails as classes modelos contém as validações dos dados, e possuem associação com a classe ActiveRecord, que realiza a persistência dos dados.


Diagrama de classes<br>

![](http://lappis.unb.br/redmine/attachments/download/2796/Model-v1.3.jpg)

### 5.2.2 View
**Descrição:** Este pacote possui a funcionalidade de apresentar os dados já modelados, engloba os pacotes que contém as classes responsáveis pela interação com o usuário, de forma a gerar uma interface com este. Este pacote pode realizar algum processamento de dado no framework utilizado, mas não deve ser algo extremamente complexo, ou que realize acesso a base de dados. Para evitar carregar as páginas web com códigos, o framework permite a utilização de classes auxiliares no pacote Helpers para manter o padrão, mas a prática de utilizar estas deve ser evitada, pois o processamento ou acesso aos dados devem ser realizados em seus respectivos pacotes Controller e Model.

### 5.2.3 Controller
**Descrição:** Este pacote que contém as classes responsáveis por fazer a interação entre os pacotes Model e View. Elas são como gerentes da aplicação, respondem as requisições feitas pelos usuários na interface aos objetos do modelo, estruturas de dados. Neste pacote está embutido as lógicas da aplicação e as regras de negócio. Neste projeto, Aondê, o nome das classes controllers terão seus nomes pluralizado na ultima palavra e os métodos terão os mesmos nomes que as ações do arquivo de configuração routers de acordo com o padrão de desenvolvimento do framework Rails.
![](http://lappis.unb.br/redmine/attachments/download/2847/controller-v1.3.jpg)