# EUC03 - Compartilhar Informações via Facebook

Versão 1.0

Histórico de Revisões

|Data|Versão|Descrição|Autor|
|----|------|---------|-----|
|09/09/2015|0.1|Criação da especificação do caso de uso|Arthur Lacerda, João Busche|
|12/09/2015|0.2|Revisão da especificação do caso de uso|Artur Bersan, Matheus Lacerda, Attany Nathaly, Eduardo Moreira|
|17/09/2015|1.0|Revisão do caso de uso|Marcelo Ferreira|


##  Descrição

O usuário terá a opção de Compartilhar informações do site em relação aos gastos via Facebook.

## 1 Ator Principal

Contribuinte Brasileiro.

## 2 Condições

### 2.1 Pré-condições

- Usuário ter executado algum dos seguintes casos de uso:

* Listar Órgãos;
* Visualizar Gastos do Órgão Público;
* Visualizar Tipos de Despesas;
* Visualizar Informações do Programa;
* Visualizar Empresas mais Contratadas.

### 2.2 Pós-condições

Não se aplica.

## 3 Fluxo básico

1. Este caso de uso se inicia quando o usuário clica no botão de compartilhar;
2. O sistema apresenta ao usuário uma página intermediária entre o sistema e o Facebook. *[FE01]*
3. Nesta página intermediária o usuário confirma o compartilhamento do conteúdo desejado. 
4. O compartilhamento é efetuado.
5. O caso de uso é encerrado.

## 4 Fluxo de exceção

  *FE01* No passo 1 do fluxo básico, caso o usuário não esteja logado, ele deverá efetuar o login no Facebook. O sistema retorna ao passo 2.
