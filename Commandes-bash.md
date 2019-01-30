Présentation des commandes **bash** utilisées lors de la session 2 ![FAIR_bioinfo](https://github.com/thomasdenecker/FAIR_bioinfo)

bash est un des langages qui permet d'executer des commandes dans un terminal.

## Conventions

* les commandes et le texte imposé par le langage bash sont donnés en gras, ex. **cd**

* les fichiers, variables, ou tout le texte "libre" (possible d'écrire ce qu'on veut) sont donnés entre "{" "}" (le couple de "{" et "}" est à supprimer des lignes de commande)

* sur un MacOSX, il faut remplacer toutes les commandes **apt-get** par **brew**

# Commandes bash 

## créer un répertoire

**mkdir {repertoire}** : MaKe DIRectory

ex. `mkdir Project`

## aller dans un répertoire

**cd {repertoire}** : Change Directory 

ex. `cd Project`

## lister les documents présents

**ls** : LiSt

ex. `ls` 

**ls -a** : l'option "-a" (All) permet d'inclure les fichiers "cachés" (ceux dont le nom commence par un ".")

ex. `ls -a`

## afficher du texte à l'écran

**echo {texte à afficher}**

ex. `echo texte`

## afficher les lignes de la fin d'un fichier

**tail {fichier}** 

ex. `tail conditions.txt` 

**tail -n {nombre de lignes} {fichier}** : l'option "-n" permet de spécifier le nombre de lignes à afficher (en commençant par la fin)

ex. afficher la dernière ligne : `tail -n 1 conditions.txt` 

**tail -n +{numéro de la ligne où commencer} {fichier}** : pour spécifier toutes les lignes sauf les premières (si on met +2, cela affiche toutes les lignes sauf la première qui, par exemple, contiendrait le titre des colonnes)

ex. `tail -n +2 conditions.txt`

## sélectionner une colonne d'un fichier

La première colonne porte le numéro 1.

**cut -f {numéro de la colonne} {fichier}**

ex. pour afficher la 7ème colonne `cut -f 7 conditions.txt`

# Autres outils qui fonctionnent comme des commandes bash une fois installés

## récupérer et installer un logiciel

**apt-get install [logiciel]** APTitude(le logiciel ubuntu qui permet de rechercher des logiciels)-get (récupérer) install (pour lancer l'installation automatique)

ex. pour installer **tree** : `sudo apt-get install tree` 

## avoir les droits de l'administrateur 

**sudo {commande}** Super User DO 

## déposer son code sur github

voir la session 1 de ![FAIR_bioinfo](https://github.com/thomasdenecker/FAIR_bioinfo)
ex. avec **git** 
```
git pull
git status
git add .
git commint -m "{objectif du commit}" 
git push
```
le fichier **.gitignore** permet de lister les fichiers qui ne doivent pas être déposés (les données, les documents word, excel, etc, ...)

# bash un peu plus avancé, coder en bash

## sortir d'un programme avant son exécution complète

**exit {code erreur}** : par convention, quand un programme "unix" s'est exécuté jusqu'au bout, il renvoie toujours l'entier "0" au terminal. S'il renvoie une valeur supérieure, cela signifie qu'une erreur (programmée et donc documentée) a été détectée.

## définir une variable et lui attribuer une valeur

**{nom de la variable} = {valeur de la variable}**

ex. `id=SRR3105699`

puis pour accéder à la valeur dans une commande : **${{nom de la varaible}}** 

ex. `echo ${id}`

## enchaîner 2 commmandes

2 commandes s'enchainent soient par un ";", soit par un "retour à la ligne" 

ex. avec le ";" : `id=SRR3105699 ; echo ${id}`

ex. avec le retour à la ligne : 
```
id=SRR3105699
echo ${id}
```

## enchaîner des commmandes dont le résultat de la première devient le point de départ de la suivante

avec un *pipe*

**{commande 1} | {commande 2}**

ex. à l'exclusion de la 1ère ligne (parce qu'elle contient les titres des colones, commande 1), afficher les valeurs de la 5ème colonne (commande 2) : 
`tail -n +2 conditions.txt | cut -f 5`

## lancer une commmande dans une autre 

**{commande 1 $( {commande 2} )}** 

ex. mémoriser la dernière ligne d'un fichier (commade2) dans une variable (commande1) : `id = $( tail -n 1 conditions.txt )`

## répéter une même commande plusieurs fois en changeant une valeur

avec une *boucle pour*

**for {variable} in {liste de valeurs} ; do {commande1} ; {commande2} ; done**

ex. boucle pour afficher les valeurs 4, 6 et 8 : 
``` 
for i in 4 6 8 ; do
    echo ${i} ;
done
```

## choisir une commande parmi plusieurs selon le résultat d'un test

**if [ {variable} {test} {valeur} ] then {commande 1.1} ; {commande 1.2} ; else {commande 2.1} ; {commande 2.2} ; fi**

ex. vérifier l'accord des valeurs de 2 variables :
```
if [ "$md5_local" == "$md5" ]
    then
        echo "Done"
    else
        echo "Nope"
        exit 1
fi
```

