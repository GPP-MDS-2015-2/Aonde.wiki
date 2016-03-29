Documento de Visão
=================
Versão 1.3
------------

Histórico de Revisões

|Data|Versão|Descrição|Autor|
|----|------|---------|-----|
|26/08/15|0.1|Visão geral do produto|Marcelo Ferreira|
|27/08/15|0.2|Posicionamento, Recursos do produto, Outros requisitos|Arthur Lacerda, Eduardo Nunes, João Busche|
|29/08/15|0.3|Descrição dos stakeholders|Eduardo Nunes, Matheus Miranda|
|30/08/15|0.4|Restrições, Outros requisitos|Artur Bersan, Matheus Miranda|
|31/08/15|0.5|Requisitos de Documentação|Arthur Lacerda, Marcelo Ferreira|
|01/09/15|0.6|Ajustes na descrição dos stakeholders, outros requisitos, posicionamento|Arthur Lacerda, Artur Bersan, Eduardo Nunes,João Busche, Matheus Miranda, Marcelo Ferreira|
|02/09/15|0.7|Introdução|Arthur Lacerda, Artur Bersan, Eduardo Nunes,João Busche, Matheus Miranda|
|02/09/15|0.8|Revisão do documento: Alternativas e concorrências|Arthur Lacerda, João Busche, Matheus Miranda|
|03/09/15|1.0|Revisão do documento|Attany Nathaly, Eduardo Moreira, Marcelo Ferreira|
|06/09/15|1.1|Revisão do documento: Visão geral, Recursos|Marcelo Ferreira, Matheus Miranda|
|13/09/15|1.2|Revisão do documento: Visão geral, Recursos|Arthur Lacerda, Eduardo Nunes,João Busche,Marcelo Ferreira, Matheus Miranda|
|28/09/15|1.3|Revisão do documento: Visão geral, Recursos|Arthur Lacerda,Marcelo Ferreira|

## 1 Introdução

### 1.1 Finalidade

A finalidade deste documento é facilitar o desenvolvimento do projeto, tornando os objetivos e características deste mais claros, para que todos os envolvidos no projeto possam visualizar o Aondê da mesma maneira.

### 1.2 Escopo

O escopo deste documento foi desenvolvido com o objetivo de explicitar as características deste projeto. Estão disponíveis no portal da transparência uma grande quantidade de dados a respeito de gastos de órgãos públicos, tais dados são muito importantes para qualquer cidadão brasileiro, porém estes dados não possuem uma interpretação tão simples. O Aondê busca minimizar este problema, melhorando a visualização e consequentemente o interesse da população por estes dados.

### 1.3 Visão geral

Este documento está organizado da seguinte forma. No incio há a introdução, onde será abordado a finalidade deste documento, também introduzirá uma breve descrição a respeito do escopo do projeto. No tópico 2, é exposto uma descrição sobre a oportunidade de negócio, o problema ao qual nossa aplicação se dispõe a resolver e o posicionamento que nosso produto terá no mercado. Em seguida o tópico 3, abordará os envolvidos no projeto e os usuários do produto final, como também especificações destes, descrição das principais necessidades do usuário. No tópico 4 é a abordado a visão geral de nossa aplicação e um resumo dos recursos do produto. E no tópico 5 são mais aprofundados os recursos do produto.
         As restrições do projeto são abordadas no tópico 6, onde é mostrado as dependências e obstáculos para a aplicação. No tópico 7 são apresentados os requisitos de sistema, desempenho e ambiental do site. No último item, é mostrado pro usuário requisitos de documentação como ajuda online, rotulação e embalagem que tratam da apresentação de informações para o usuário.

## 2 Posicionamento

### 2.1 Oportunidade de Negócios
	
A proposta dos dados abertos é tornar público assuntos relevantes para a sociedade de forma que qualquer cidadão brasileiro tenha acesso a eles, porém na prática, isso não ocorre de forma tão simples. No site Portal da Transparência http://transparencia.gov.br/ temos acesso à uma grande quantidade de planilhas que contém gastos de órgãos da federação, porém a visualização não é fácil e nem intuitiva.
         A equipe tem como objetivo tornar os gastos dos órgãos do país visíveis a todos, tendo como meta a finalização e publicação do site.

### 2.2 Descrição do Problema

|O problema de|afeta|cujo impacto é|uma boa solução seria|
|-------------|-----|-------------|-----------------|
|dificuldade na visualização e compreensão dos dados publicados pelo governo federal em relação aos gastos feitos pelos órgãos|o contribuinte brasileiro|desconhecimento da real despesa realizada por cada área administrativa do país|a seleção dos dados, para exibí-los de forma mais amigável para o usuário, utilizando se de rankings de projetos, gráficos demonstrativos de órgãos públicos e, também, disponibilizando áreas do sistema para interação do usuário com o projeto, como comentários.|

### 2.3 Sentença de Posição do Produto
		
|Para|Que|O Aondê|Que|Diferente de|Nosso produto|
|---|----|--------|---|------------|-------------|
|todos os brasileiros com interesse nas despesas federais|Querem compreender em que os órgãos estão aplicando a verba disponível|é uma aplicação web|torna possível uma melhor interpretação do tipo de gastos feitos por cada órgão brasileiro|Siga Brasília, Mapa da transparência, Móvel SC e Indicadores SEF SC, os quais não apresentam dados em âmbito nacional, e da aplicação PEBA, que tem como objetivo apresentar gastos feitos por políticos.|Mostra os dados fornecidos pelo governo no portal da transparência, em que as despesas, órgãos e tipo de gastos estarão separados por tópicos e rankings, dessa forma, possibilita uma melhor interpretação de todo o conteúdo fornecido.|

## 3 Descrições dos Envolvidos e dos Usuários

### 3.1 Resumo dos Envolvidos

|Nomes|Descrição|Responsabilidades|
|-----|---------|-----------------|
|Desenvolvedores|Alunos da disciplina de Métodos de Desenvolvimento de Software|Desenvolver o produto: O Aondê|
|Gestores|Alunos da disciplina de Gestão de Portfólio e Projetos de Software|Gerir a equipe de desenvolvedores|
|Coachs|Monitores da disciplina de Métodos de Desenvolvimento de Software e Gestão de Portfólio e Projetos de Software|Auxiliar equipe de desenvolvedores e gestores|
|Professores|Ministram as disciplinas de Métodos de Desenvolvimento de Software e Gestão de Portfólio e Projetos|Responsáveis por avaliar o processo de desenvolvimento e gerência do projeto|

### 3.2 Resumo dos usuários

|Nomes|Descrição|
|-----|---------|
|Contribuintes brasileiros|São os cidadãos brasileiros que pretendem ver como são gastas as suas contribuições pelos Órgãos federais|

### 3.3 Ambiente do usuário

O objetivo do projeto é desenvolver um ambiente que possa ser agradável ao usuário, e de fácil interação. Espera-se que qualquer usuário interessado em visualizar determinada categoria de dados, possa ter acesso a eles sem qualquer dificuldade ou ajuda.
         O projeto visa um produto que será implementado na forma de uma aplicação WEB, de forma que, o produto seja de fácil acesso para todos, e que o usuário não gaste muito tempo tentando compreender as funcionalidades da aplicação, ou seja, um usuário que está acessando a aplicação pela primeira vez conseguirá uma ótima interação.
         Em cada ciclo de interação do usuário, este encontrará as informações que busca em questão de alguns minutos, dependendo apenas da conexão de internet do usuário, podendo assim haver pequenas variações no tempo de uso desse.
         A aplicação possui poucas condições de restrições ambientais. Essa poderá ser acessada tanto em computadores, como em plataformas mobile (Tablets e Smartphones). Serão implementadas integrações com redes sociais, para que o usuário tenha uma interação maior com o sistema.
         Como a aplicação estará hospedada em um servidor WEB, ela será executada no Browser, portanto, qualquer um dos navegadores a seguir suportarão a aplicação: Google Chrome, Mozilla Firefox.

### 3.4 Perfis dos usuários
	
#### 3.4.1 População em geral

|Representante|Descrição|Tipo|Responsabilidades|Envolvimento|
|-------------|---------|----|-----------------|------------|
|Contribuinte brasileiro|Qualquer cidadão com acesso à internet poderá ter acesso às funcionalidades da aplicação, mas como o conteúdo abordado é de um teor mais sério, será voltada para usuários que já começaram a construir um senso crítico a respeito dos gastos do país.|Todos os tipos de usuários serão capazes de utilizar a aplicação, exceto os que possuam alguma condição física e/ou mental especial|O usuário não possuirá responsabilidades em relação ao sistema. Caso deseje, o usuário poderá deixar comentários e compartilhar conteúdos utilizando as redes sociais, ou fazer discussões a respeito de assuntos que achem importantes.|O usuário não está diretamente envolvido no desenvolvimento do projeto.|

### 3.6  Principais Necessidades dos Usuários ou dos Envolvidos
			
|Necessidade|Solução Atual|Soluções Propostas|
|-----------|-------------|------------------|
|Visualizar os gastos de cada órgão|Visualizar somente os dados, sem informações através do portal da transparência|Facilitar o acesso as informações e agradável visualização destes|
|Compartilhar uma informação presente no sistema|Funcionalidade de compartilhamento em redes sociais|Inserir área para compartilhar as informações em redes sociais pelos contribuintes|
|Saber as empresas mais contratadas pelas entidades públicas|Não há|Inserir tabelas e ranking que apresentem as empresas mais contratadas|
|Verificar inconsistências em relação aos gastos|Não há|Identificar gastos incoerentes e suspeitas|
|Visualizar informações dos programas dos órgãos públicos|Não há|Inserir tabelas e gráficos com as informações de cada programa|
|Visualizar tipos de gastos dos órgãos públicos|Não há|Inserir um gráfico com os tipos de despesas declaradas e o valor monetário gasto por este tipo|

### 3.7 Alternativas e concorrência

#### 3.7.1 Siga Brasília
	
O Siga Brasília é um aplicativo para mobile, que também está hospedado em plataforma Web, e que trabalha com visualização de dados abertos. Esta aplicação informa aos usuários informações sobre despesas, receita e remunerações. Embora apresente funcionalidades semelhantes este se difere do nosso software em dois aspectos: primeiramente, o Siga Brasília não apresenta dados conclusivos com relações às informações apresentadas. Em segundo lugar, este trata de dados apenas relacionados ao Distrito Federal, e não de caráter nacional, como o software que desenvolveremos.

#### 3.7.2 Transparência Móvel SC
	
O aplicativo Transparência Móvel SC traz informações como pagamento a fornecedores, convênios, diárias, remuneração dos servidores, o Balanço Geral do Estado. Apesar de também tratar de dados abertos relacionados a gastos, esse aplicativo não aborda gastos por órgãos públicos, além deste abordar dados apenas do estado de Santa Catarina(SC) .

#### 3.7.3 Indicadores SEF SC

O aplicativo Indicadores SEF SC traz informações sobre ICMS, Folha, Aplicação Constitucional em Saúde e Educação, Despesas, Repasse aos Poderes, Dívida Ativa, Previdência, Precatórios e Dívida. Este aplicativo também aborda dados relacionados à despesas públicas, mas novamente, diferentemente do nosso software, este não faz uma abordagem por órgãos e trata apenas de dados do estado de Santa Catarina(SC).

#### 3.7.4 Mapa da transparência
	
O Mapa da Transparência é uma aplicação que utiliza os dados abertos do Governo e gera uma visualização através de mapas e gráficos interativos, apontando diretamente os órgãos e as regiões onde os recursos são aplicados. A principal diferença deste para o nosso software, é que o mapa da transparência apenas aborda dados relacionado ao estado do Rio Grande do Sul, enquanto a aplicação que estamos desenvolvendo abordará dados relacionados a gastos de órgão por todo o Brasil.

#### 3.7.5 Peba

O Peba é uma aplicação WEB, que utiliza dados abertos e tem como objetivo principal mostrar informações sobre os deputados brasileiros, tendo foco principal nos gastos realizados por estes. A principal diferença do Peba para a nossa aplicação, é que este aborda dados apenas sobre políticos e não exibe informações a respeito de órgãos públicos como a nossa aplicação.

## 4 Visão geral do produto

### 4.1 Perspectiva do produto

Neste projeto, as informações dos órgãos públicos disponíveis no portal da transparência do Brasil, serão processadas e disponibilizadas de forma que o usuário consiga entendê-las facilmente, desta forma O Aondê dependerá da alimentação da base de dados constantes advindas do governo.
         O usuário interagirá com o sistema, visualizará comparativos, gráficos e se informará melhor sobre o que está exposto no site, assim O Aondê torna-se mais convidativo e mantém o interesse daqueles que o visitarão.

### 4.2 Resumo dos recursos

|Benefícios para o cliente|Recursos de suporte|
|-------------------------|-------------------|
|Visualizar as informações de forma simplificada.|Gráficos que exibem a análise dos históricos de gastos e orçamentos dos órgãos.|
|Menos tempo para encontrar informações de órgãos.|As informações dos gastos de cada órgão estarão em páginas web separadas.|
|Visualização dos programas do governo e o quanto foi gasto.|Os programas do governo terão suas páginas web com informações do quanto foi gasto.|
|Menos tempo para encontrar informações de programas|Uma área de busca pelo nome do programa.|
|Compartilhar informações do site com outros usuários.|Uma área para compartilhar as páginas dos órgãos públicos em redes sociais.|
|Identificar empresas mais contratadas pelo órgão público.|Uma área para o ranking de empresas mais contratadas pelos órgãos.|
|Visualizar os tipos de gastos feitos pelos órgãos.|Gráfico com os tipos de despesas.|
|Visualizar os tipos de gastos por função feitos pela federação.|Uma página web com um gráfico indicativo dos que possuem maior valor.|


### 4.3 Suposições e dependências

Para transmitir informações corretas, é necessário que o governo federal mantenha o programa do Brasil transparente para que novas informações relativas a gastos possam ser adicionadas a base de dados. O sistema exige um servidor com serviço web para estar disponível ao usuário final.

## 5 Recursos

Todas as funcionalidades presentes neste projeto terão como base as informações tiradas das planilhas dos dados abertos.

* *Exibir Gastos de Cada Órgão:* Neste recurso mostraremos aos usuários, por meio de gráficos, os gastos 	que cada órgão da federação possui.

* *Informações sobre Cada Órgão:* Neste recurso traremos para os usuários certas informações como: quantidade de visualizações por parte do usuário que cada órgão público teve, verificação do orçamento, analise temporal dos gastos, programas relacionados ao órgão e empresas contratadas.

* *Informações sobre os Programas:* Neste recurso trazemos para os usuários informações sobre os programas dos órgãos, como: quanto foi gasto com cada programa e listagem dos programas.

* *Exibir os tipos de despesas de cada órgão público:* Este recurso identifica os tipos de despesas realizadas pelos órgãos e revela o tipo que mais tem sido declarado por estes.

* *Funcionalidade interativa relacionada aos valores gastos:* Neste recurso sera feita uma interação com o usuário, este poderá compartilhar os dados por ele encontrados por meio de redes sociais.

* *Buscar órgão público, programa ou empresa:* Este recurso possibilita a busca de uma determinada entidade pública, um programa em específico ou empresa já contratada, por meio de palavras-chaves digitadas pelo usuário.

* *Exibir gastos com empresas e suas contratações:* Neste recurso, as empresas contratadas serão exibidas em uma tabela, sendo possível escolher qual o critério de organização das empresas da lista.

* *Exibir o gasto total por cada função:* Neste recurso, são calculados os gastos totais por cada tipo de função declarado pelos órgãos públicos da federação e mostrados ao usuário estas informações.


## 6 Restrições

O sistema apresentado, terá uma difícil comunicação com estrangeiros, pois ele não será traduzido da sua língua materna (o português), pois esse não é o foco do projeto em si, e sim transformar dados abertos de órgãos públicos brasileiros em informação de fácil acesso para os mais interessados nesse tipo de conhecimento, os contribuintes nacionais.
Para que os dados apresentados no site se mantenham atualizados é necessário a publicação de novos dados pelo portal transparência.

## 7 Outros Requisitos do Produto

O Aondê funcionará em plataformas que tenham um browser capaz de exibir o conteúdo, logo poderá ser acessado por celulares, computadores, notebooks, tablets entre outros.
Há uma grande quantidade de dados a serem manipulados, entretanto com a filtragem e seleção deles, é esperado que o software adquira um melhor desempenho em relação ao processamento desses dados.

### 7.1 Requisitos do Sistema

A aplicação funcionará independente de qualquer plataforma, tanto em desktops quanto em dispositivos móveis, uma vez que, a aplicação sera executada no Browser, entretanto o aplicativo será desenvolvido para os navegadores a seguir: Google Chrome e Mozilla Firefox.

### 7.2 Requisitos de Desempenho

Quando levado em consideração que a velocidade da internet do usuário final é o fator mais relevante que pode interferir diretamente no desempenho do software, o tempo de acesso a aplicação poderá variar.

### 7.3 Requisitos Ambientais

Como o projeto consiste em uma aplicação web, uma condição de uso é a necessidade de conectividade com a internet, para que os recursos de bancos de dados necessários para o funcionamento sejam acessados. Também é preciso de um navegador web de acordo com cada plataforma, seja móvel como Android e IOS ou outros sistemas como Linux, MAC ou Windows.
         A manutenção da aplicação, dependerá da atualização das informações do portal da transparência, assim como do portal que disponibiliza os orçamentos de cada órgão público, além da busca por atender o feedback dos usuários com sugestões e outras interações em relação ao sistema.

## 8 Requisitos de Documentação

### 8.1 Rotulação e Embalagem

A interface funcionará de forma intuitiva e de fácil visualização de conteúdo. Explora-se os conceitos de “data visualization”, portanto o site busca o entendimento rápido e fácil de tudo o que é apresentado. Para que isso ocorra, serão exibidas caixas de textos com explicações sobre os gráficos, rankings, imagens e hyperlinks que necessitem de alguma informação adicional além do próprio nome, tornando a visita ao site mais amigável.
