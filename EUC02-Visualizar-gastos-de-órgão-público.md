# EUC - Visualizar Gastos do Órgão Público

Versão 1.0

Histórico de Revisões

|Data|Versão|Descrição|Autor|
|----|------|--------|------|
|09/09/2015|0.1|Criação da especificação do caso de uso|Eduardo Nunes, Marcelo Ferreira|
|12/09/2015|0.2|Revisão da especificação do caso de uso|Eduardo Nunes, Marcelo Ferreira, Attany Nathaly, Eduardo Moreira|
|17/09/2015|1.0|Revisão do caso de uso|Marcelo Ferreira|



##   Descrição

 Este caso de uso apresenta ao ator contribuinte brasileiro os gastos de um órgão público.

##  1 Ator Principal

 Contribuinte Brasileiro.

##  2 Condições

### 2.1 Pré-condições

 Não se aplica.

### 2.2 Pós-condições

 A quantidade de visualizações do órgão público visitado é incrementado em uma unidade.

##  3 Fluxo básico

 Este caso de uso inicia quando o usuário clica no link para visualizar página do órgão público.

1. Exibe os gastos do órgão público em um gráfico.
2. O usuário seleciona a opção de exibir o orçamento do órgão público. *[PE01]*
3. O usuário seleciona o intervalo de tempo dos gastos do órgão público.
4. O sistema atualiza o gráfico conforme o período de tempo selecionado.
5. Usuário escolhe visualizar os programas. *[PE02]*
6. Usuário seleciona exibir tipos de despesas. *[PE03]*
7. Usuário clica para visualizar empresas mais contratadas. *[PE04]*
8. O caso de uso é encerrado.

##  4 Fluxo de exceção

 *PE01* Extender o caso de uso Visualizar Orçamento do Órgão Público.

 No passo 2 do fluxo principal, deve ser extendido o caso de uso Visualizar Orçamento do Órgão Público para que o usuário possa comparar o orçamento com os gastos. O sistema retorna ao passo 8.

 *PE02* Extender o caso de uso Visualizar Informações do Programa

 No passo 5 do fluxo principal, deve ser extendido o caso de uso Visualizar Informações do Programa a fim de acompanhar programas relacionados ao órgão público. O sistema retorna ao passo 8.

 *PE03* Extender o caso de uso Visualizar Tipos de Despesas

 No passo 6 do fluxo principal, deve ser extendido o caso de uso Visualizar Tipos de Despesas com objetivo de exibir as declarações de cada tipo de despesa que o órgão público fez. O sistema retorna ao passo 8.

 *PE04* Extender o caso de uso Visualizar Empresas mais Contratadas.

 No passo 7 do fluxo principal, deve ser extendido o caso de uso Visualizar Empresas mais Contratadas para que o usuário tenha conhecimento das empresas mais contratadas pelo órgão. O sistema retorna ao passo 8.
