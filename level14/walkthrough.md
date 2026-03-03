On a plus rien
seulement getflag
Go utiliser gdb
Pour cette partie je vais aller plus en detail
Disass le main
lorsquon essaie de run, ptrace check si un debugger est actif et exit. Go bypass le ptrace (main + 67)
On remarque quil ya plien de strings qui passent par la fonction des
On remarque que la string du dernier exo est dans les strings de getflag
on en conclue quelle est appelee a lavant dernier call de des
On va chercher le dernier call de des
on se fout la 
Taddaaaaa (+segfault hehehehiweu2hferwi)
