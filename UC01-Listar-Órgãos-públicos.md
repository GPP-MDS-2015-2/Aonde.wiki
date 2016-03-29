# EUC - Listar Órgãos Públicos

Versão 1.0

Histórico de Revisões

|Data|Versão|Descrição|Autor|
|----|-----|-----------|---|
|09/09/2015|0.1|Criação da especificação do caso de uso|Artur Bersan, Matheus Lacerda|
|12/09/2015|0.2|Revisão da especificação do caso de uso|Artur Bersan, Matheus Lacerda, Attany Nathaly, Eduardo Moreira|
|17/09/2015|1.0|Revisão do caso de uso|Marcelo Ferreira|
|19/09/2015|1.1|Mudança na formatação|Eduardo Moreira|

##  Descrição

 Este caso de uso apresenta ao ator contribuinte brasileiro uma lista dos órgãos públicos.

## 1. Ator Principal

 Contribuinte Brasileiro.

## 2. Condições

###  2.1 Pré-condições

 Não se aplica.

###  2.2 Pós-condições

 Não se aplica.

## 3 Fluxo básico

1. Este caso de uso se inicia quando o usuário clica no link órgãos públicos na tela principal do sistema.
2. Exibe a lista geral dos órgãos públicos ordenada pela quantidade de visualizações. 
3. O usuário escolhe o tipo de ordenação da lista de órgãos públicos.
4. Atualiza a lista de órgãos públicos conforme o tipo de ordenação selecionada.
5. O usuário clica em um dos órgãos da lista. *[PE01]*
6. O caso de uso é encerrado.


## 4 Fluxo de exceção

*PE01* Extender o caso de uso Visualizar Gastos dos Órgãos Públicos.

No passo 5 do fluxo principal deve ser extendido o caso de uso Visualizar Gastos dos Órgãos Públicos, com o objetivo de visualizar informações de um órgão específico.