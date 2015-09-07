### Estruturação

O repositório está dividido em 2 _branchs_ principais:
* _master_
* _devel_

A _master_ será utilizada como _branch_ estável, todo código presente nela estará devidamente testado e finalizado.

A _devel_ será utilizada para controle de entregas, cada iteração será desenvolvida dentro desta _branch_, e para cada funcionalidade deverá ser criada uma nova _branch_. Cada funcionadalidade concluída será integrada à _branch devel_. Ao término da iteração/_sprint_, caso seja declarada concluída, a _branch devel_ será integrada à _branch master_.

Quando uma funcionalidade for concluída, a equipe de MDS deverá realizar um _pull___request_, a equipe de GPP deverá analisar e aceitar ou não, caso seja aceita a _branch_ será integrada à _branch devel_.

### Esquemático Visual

````
master-------------------------------------O-----------------O  <- (código pronto e estável)
  \                                       /                 /   <- (iteração finalizada)
   devel---------------O-----------------O-----------------O    <- (funcionalidade concluída)
     \                / \               / \               /
      funcionalidade1    funcionadalide2   funcionalidade3     
````