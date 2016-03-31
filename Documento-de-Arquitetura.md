# Documento de Arquitetura de Software

## Histórico da Revisão

|Data|Versão|Descrição|Autor|
|----|------|--------|------|
|12/09/15|0.1|Representação da arquitetura|Marcelo Ferreira|
|13/09/15|0.2|Visão de caso de uso|Arthur Lacerda, Artur Bersan, Eduardo Nunes, João Busche, Marcelo Ferreira, Matheus Miranda|
|29/08/15|0.3|Visão lógica|João Busche, Marcelo Ferreira, Matheus Miranda|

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

representação da arquitetura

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

5.                  Visão Lógica

[Esta seção descreve as partes significativas do ponto de vista da arquitetura do modelo de design, como sua divisão em subsistemas e pacotes. Além disso, para cada pacote significativo, ela mostra sua divisão em classes e utilitários de classe. Apresente as classes significativas do ponto de vista da arquitetura e descreva suas responsabilidades, bem como alguns relacionamentos, operações e atributos de grande importância.]

5.1               Visão Geral

[Esta subseção descreve toda a decomposição do modelo de design em termos de camadas e de hierarquia de pacotes.]

5.2               Pacotes de Design Significativos do Ponto de Vista da Arquitetura

[Para cada pacote significativo, inclua uma subseção com o respectivo nome, uma breve descrição e um diagrama com todos os pacotes e classes significativos nele contidos.

Para cada classe significativa no pacote, inclua o respectivo nome, uma breve descrição e, opcionalmente, uma descrição de algumas de suas responsabilidades, operações e atributos mais importantes.]

6.                  Visão de Processos

[Esta seção descreve a decomposição do sistema em processos leves (threads simples de controle) e processos pesados (agrupamentos de processos leves). Organize a seção em grupos de processos que se comunicam ou interagem. Descreva os modos principais de comunicação entre processos, como transmissão de mensagens e interrupções.]

7.                  Visão de Implantação

[Esta seção descreve uma ou mais configurações da rede física (hardware) na qual o software é implantado e executado. Ela é uma visão do Modelo de Implantação. Para cada configuração, ela deve indicar no mínimo os nós físicos (computadores, CPUs) que executam o software e as respectivas interconexões (barramento, LAN, ponto a ponto e assim por diante.) Inclua também um mapeamento dos processos da Visão de Processos nos nós físicos.]

8.                  Visão de Implementação

[Esta seção descreve a estrutura geral do modelo de implementação, a divisão do software em camadas e subsistemas no modelo de implementação e todos os componentes significativos do ponto de vista da arquitetura.]

8.1               Visão Geral

[Esta subseção nomeia e define as diversas camadas e o seu conteúdo, as regras que determinam a inclusão em uma camada específica e as fronteiras entre as camadas. Inclua um diagrama de componentes que mostre os relacionamentos entre as camadas. ]

8.2               Camadas

[Para cada camada, inclua uma subseção com o respectivo nome, uma lista dos subsistemas localizados na camada e um diagrama de componentes.]

9.                  Visão de Dados (opcional)

[Uma descrição da perspectiva de armazenamento de dados persistentes do sistema. Esta seção será opcional se os dados persistentes forem poucos ou inexistentes ou se a conversão entre o Modelo de Design e o Modelo de Dados for trivial.]

10.             Tamanho e Desempenho

[Uma descrição das principais características de dimensionamento do software que têm um impacto na arquitetura, bem como as restrições do desempenho desejado.]

11.             Qualidade

[Uma descrição de como a arquitetura do software contribui para todos os recursos (exceto a funcionalidade) do sistema: extensibilidade, confiabilidade, portabilidade e assim por diante. Se essas características tiverem significado especial, como, por exemplo, implicações de proteção, segurança ou privacidade, elas devem ser claramente delineadas.]