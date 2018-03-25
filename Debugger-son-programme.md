Lorsque l'on travail sur programme il n'est pas rare, voir fréquent que ce dernier "ne fonctionne pas". Qu'il s'agisse d'un simple bug ou d'un problème de logique la réaction face à un programme n'effectuant pas ce que l'on souhaite est souvent la même.

![but why ?](https://media0.giphy.com/media/eauCbbW6MvqKI/giphy.gif)

Ce guide, inspiré de [_a field guide of Debugging_](http://staging.p5js.org/tutorials/debugging.html) du Eductaion Working Group, à pour objectif de donner quelques clés pour arriver à comprendre pourquoi son programme ne fonctionne pas et résoudre le problème

# Savoir relire son programme
Face à un bug, la première étape consiste à changer de perspective, il s'agit davantage de comprendre la raison pour laquelle le programme réagit comme cela plutôt que de repenser son algorithme. Pour cela il va faut revenir sur chaque étape de son programme, relire les fonction et variables pour définir l'origine du problème. Les commentaire présent dans votre programmes vont vous être d'une grande aide dans la mesure où ils vous permettront de (re) comprendre la manière dont vous avez architecturé votre pensée. Si vous n'avez pas commenté votre code, c'est le moment de le faire. C'est également le moment de bien nommé vos variables et fonctions pour mieux en comprendre le sens.

```
function t(t_, tm_) {
  return t%tm;
}
```
Ici la fonction t(tm) n'est pas explicite et il est difficile d'en comprendre le sens et son utilisation. Une meilleur définition de vos fonction associée aux commentaires vous aideront à mieux comprendre votre programme

```
/*
La fonction suivante renvoie un temps passé en boucle à partir d'un temps s’incrémentant 
de manière constante et un temps maximum. Pour ce faire nous utilisons un % (modulo) 
permettant de renvoyer le reste d'une division, ainsi pour une valeur s'incrémentant 
de manière constante nous obtenons alors un pattern se répétant en boucle.
exemple : temps = secondes, tempsMax = 4 alors
temps % tempsMax = 
0   %    4       = 0
1   %    4       = 1
2   %    4       = 2
3   %    4       = 3
4   %    4       = 0
5   %    4       = 1
6   %    4       = 2
7   %    4       = 3
...
*/
function boucleDeTemps(temps_, tempsMax_){
  return temps_ % tempsMax_;
}
```
Ici la fonction ```boucleDeTemps()``` devient alors plus compréhensible et lisible.

# Avant de commencer
Avant de commencer la moindre étape de "debugging" il est important de sauvegarder une copie de son programme en l'état. Si vous n'arrivez pas à débugger le problème ou que ce dernier empire par l'ajout de nouveaux problème, vous serez content de revenir à une version précédente. Par ailleurs cela vous évitera également de supprimer une version qui pourrait être intéressante au fil de votre recherche pour faire fonctionner votre programme.

# Debugger votre programme
## Vérifier la base de votre programme
De nombreuses fois le bug de programme se trouvera être un simple oubli ou une erreur fréquente équivalente à ne pas avoir brancher son ordinateur à la prise secteur. Vous devez donc commencer par vérifier les bases de votre programmes tel que :
 
* Êtes-vous bien en train d'éditer le fichier que vous faite actuellement tourner sur votre ordinateur/navigateur ?
* Avez-vous bien chargé toute les librairie ? Les liens relatif vers celles-ci sont-il bon ?
* Vos fichier externes sont-ils bien dans les dossier appelés par votre programme ?
* Êtes vous bien en train de tester votre programme sur votre webserver local ?

## Est-ce un bug ou une mauvaise instruction ?
Afin de définir si le problème vient d'une erreur de programmation ou d'instruction vous pouvez suivre les étapes suivantes : 
* Votre programme affiche-t-il quelque chose ?
  * Si oui; cela correspond-il à ce que vous cherchiez à faire ?
    * Si oui; il n'y a pas d'erreur
    * Si non; l'erreur provient d'une mauvaise instruction
  * Si non; l'erreur fait "crasher" le programme, cela peut venir d'un fichier manquant (problème de dépendance), de variables, de librairies... Vérifier l'étape sur les bases de votre programme et ouvrez la console

## Utiliser la console
Pour debugger votre programme vous devez utiliser la console de votre navigateur : 
* Chrome : ```CTRL + SHIFT + I```
* Firefox : ```CTRL + SHIF + K```
* Safari : ``` CMD + OPTION + C ```

La console du navigateur permet d'afficher l'ensemble des **logs** de votre programme ainsi que les erreurs. La lecture de celle-ci vous permet de cibler une erreur ainsi que la ligne où celle-ci se produit dans votre programme.

![Console de chrome présentant une erreur](https://www.arivaux.com/preprod/cc-2018/codevember2017/ConsoleLog_0.png)

L'exemple ci-dessus présente la console de chrome indiquant une erreur. L'erreur reportée est la suivante : 
```
Uncaught ReferenceError: posX is not defined                  pen.js:23
    at draw (pen.js:23)
    at e.redraw (p5.min.js:8)
    at e.<anonymous> (p5.min.js:7)
    at e.<anonymous> (p5.min.js:7)
    at new e (p5.min.js:7)
    at e (p5.min.js:7)
```
Ici l'erreur nous indique une erreur de référence; la variable ```posX``` n'est pas définie. L'erreur à lieu dans la fonction ```draw()``` à la ligne 23 du programme pen.js. Cela signifie qu'à la ligne 23 le programme cherche à appeler une variable qui n'existe pas.

Il est aussi utile d'utiliser des **logs** dans votre programme afin de vérifier si se dernier effectue correctement votre fonction. L'exemple suivant se présentera de la manière suivante dans votre console : 
```
var number = 4;
var testNumber = isEven(number);
console.log("Le nombre test "+number+" est-il pair ? "+testNumber);

function isEven(number_){
  if(number_ % 2 == 0){
    return true;
  }else{
    return false;
  }
}
```
![Console de chrome affichant un log](https://www.arivaux.com/preprod/cc-2018/codevember2017/ConsoleLog_1.png)

## Chercher de l'aide
Si malgré tous ces recherches et essais vous n'arrivez pas à débugger votre programme vous pouvez également vous tourner vers de nombreux site où trouvez de l'aide. Pour ce faire vous pouvez : 
* Faire une recherche du message d'erreur sur Google. Il y a de grande chance que vous ne soyez pas le seul à avoir ce problème.
* Chercher sur les forum/plateformes dédiées aux librairies ou developpement telle que : 
* * Le forum processing/p5js : https://forum.processing.org/two/
* * La plateforme communautaire de developpement : Stack Overflow : https://stackoverflow.com/
* * La plateforme communautaire de developpement de jeux Unity3D : https://forum.unity.com/
* * La plateforme communautaire de developpement Game Stack : https://gamedev.stackexchange.com/
* * La plateforme communautaire de developpement Codepen : https://codepen.io/
* * Le guide javascript de MDN (Mozillan Developer Network) : https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide
* * La référence Javascript par MDN : https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference

Vous pouvez également demander de l'aide auprès des autres étudiants de la classe ou de vos enseignants directement.

## Toujours pas de piste : Ouvrir une "issue" sur le GitHub du cours
Si après tous vos tests vous n'arrivez toujours pas à trouver la solution à votre erreur vous pouvez ouvrir une issue sur le repository du cours. Pour cela suivez les étapes suivante : 
* Rendez-vous sur la section [_issues_](https://github.com/alexr4/CC2018-eartsup/issues) du cours
* Cherchez parmi les issues présente si quelqu'un n'a pas déjà eu le même problème.
* * Si oui; vérifier s'il y l'issue est fermé
* * * Si oui; suivez les réponses indiqués
* * * Si non; ajouter une commentaire à l'issue en cours en remontant vos problèmes.
* * Si non; ouvrez une issue

### Ouvrir une issue
Pour ouvrir une issues; cliquez sur **new issue**.
* Sur la colonne de droite sélectionnez : 
* * **Assignees** : la personne à assigner en aide sur votre problème (enseignants, étudiants)
* * **Label** : Type d'issue (bug, demande d'aides...)
* Suivez la nomenclature de l'issue en répondant aux questions posez dans la description de votre issue
* Soumettez votre problème en cliquant sur **Submit new Issue**