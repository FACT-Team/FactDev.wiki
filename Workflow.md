Afin de développer au mieux le logiciel, et d'avoir le meilleur arbre d'historique possible, nous allons utiliser un workflown organisé en branches.

# Le workflow feature branch
Le principe est simple : une issue = une branche.

Ci-dessous, l'arbre que nous devrions avoir : 
![](http://nicoespeon.com/assets/img/git/github-flow-branching-model.jpg)

## Le principe
- Tout ce qui est dans master peut être déployé en production
- Créer des branches nommées ainsi : sprintn-noIssue-recapissue
- Pousser sur origin régulièrement : Permet de communiquer sur votre avancement
- Ouvrir une Pull Requests
- Fusionner uniquement après une revue de code.

Je vais détailler ces différents étapes, et concrêtement de quelle manière nous allons appliquer ces règles.

## Allez, zou, nouvelle branche !
Vous avez choisis une issue ? Vous pouvez commencer à la développer ? Première chose, s'affecter l'issue ! 
ENsuite…
```
git checkout -b sprintn-noIssue-recapIssue 
```
Cette commande va créer la nouvelle branche, et vous y faire basculer automatiquement dessus. 

## Poussez, Poussez !
```
git push origin sprintn-noIssue-recapIssue
```
Pousser sur origin régulièrement, c'est important, et c'est chouette ! Ça ne mange pas de pain, et c'est rapide.

## C'est terminé ? On ouvre une Pull Requests !
Tout d'abord, assurez d'avoir bien poussé la dernière version du code via un `git push origin sprintn-noIssue-recapIssue`. 

Ensuite, on va sur Github, et on créé une PR via l'outil adequat, on demande à fusionner votre branche dans master. 
Un message clair détaillant celle-ci. 

## Je veux encore bosser moi ! 
Si vous avez envie de faire beaucoup de boulot, votre dernière fonctionnalité n'aura pas eu le temps d'être relue et intégré… Mais pas de soucis, y'a toujours du boulot ne nécessitant pas ce que vous venez de faire.

Pour recommencer à bosser, on retourne sur master.
```
git checkout master 
```

Vous êtes donc sur la branche stable, pour recommencer à bosser… Il suffit de repartir au début de ce document, et ça repart ! 

## Intégration continue ? 
Le système des pull requests va être utile à plusieurs choses. Tout d'abord, ça va forcer la relecture de code comme dit précédemment. Déjà, ça peut permettre de voir des coquilles où des trucs pas beau. Et de vérifier que les besoins de la user story soient bien réglés. 

Ensuite, ça permet de facilement intégrer le boulot dans une branche master, qui comme dit plusieurs fois, sera systématiquement **stable**.

Pour le moment, seul @aroquemaurel s'occupera de l'intégration… Prochainement tout le monde pourrait s'y coller, mais idéalement, ça ne doit pas être la même personne qui à développé que celle qui intègre.

## Au boulot !
BOn, ben maintenant, vous êtes fin prêt, on peut bosser ! 

Enjoy guys, and have fun ! :)


