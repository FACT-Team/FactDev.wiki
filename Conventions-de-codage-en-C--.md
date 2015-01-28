Voici les conventions écritures que nous avons fixé, il faudra les respecter pour que nous ayons un code propre et homogène, de plus elles ont été fixés pour que ce soit le plus simple pour nous (lecture rapide, propreté etc...).

**/!\ Elles peuvent encore être modifiées, nous en discuteront.**

## English, of course ! 
Tout le code, et les commits, doivent être rédigés en Anglais. Soit, les noms de classes, de méthodes, de fichiers, de variables, d'attributs, et même les commentaires ;-)
C'est pas compliqué, mais au moins, on se met tous d'accord, et puis voilà :)

## Le nommage

### Les attributs
Les attributs doivent toujours commencer avec une minuscule, pour séparer les mots, on les sépare avec une majuscule : utilisation de la Camel Case.
Les noms de variables claires et explicite, quitte à ce qu'il soit un peu long, on a l'auto complétion que diable! Donc les variables d'une lettre, à bannir! (à part le i dans le cas d'un for, s'il n'est pas réutilisé après le for)

Les attributs seront préfixé par _ afin de pouvoir les reconnaître facilement.

``` C++
int _superField;
bool _youLostTheGame;
```

### Les noms de constantes
Les constantes doivent être tout en majuscule, les différents mots de la constante sont séparés par des underscore (_). Même remarque que pour les attributs, choisissez des noms de constante clair, compréhensible par tous, pas seulement par ceux qui sont dans votre tête!

``` C++
const int MY_BEAUTIFUL_CONSTANT;
const bool YOU_LOST_THE_GAME_AGAIN;
const QString CONST;
```

### Les noms de méthodes
Les méthodes doivent commencer par une minuscule, et séparer les différents mots par une majuscule(Camel case). 

Les fonctions ne retournant rien (procédures) doivent toujours être à l'infinitif. 

À l'opposé les fonctions retournant quelques choses doivent être au participe passé. 
Il faut décomposer au maximum, n'hésitez pas à faire une méthode `private` si besoin est, c'est toujours plus clair d'avoir une fonction, dictant explicitement ce qu'elle fait par son nom que 10 lignes de code bizarroïdes avec 2-3 lignes de commentaire! Et donc, les noms de fonctions sont essentiels!!

``` C++
void display(String textToDisplay) {
    qDebug() << texteAAffiche;
}

bool test(int first, int second) {
    return (first < second);
}
```

#### Les accesseurs
Les getters et les setters doivent être respectivement préfixés par `get` et `set` suivi du nom *exact* de l'attribut, même si le get ne respecte pas la convention de Qt.

``` C++
int getValue();
void setValue(int);
```

### Les noms de classes ou d'interface
Les noms de classe ou d'interface doivent tous commencer par une majuscule, les différents mots sont séparés par une majuscule, choisissez des noms de classes claires! 
(oui, je me répète, mais c'est ce qui fait toute la compréhension facile, ou non, d'un programme les noms de variables, classe, paramètre, méthodes etc... )

## L'indentation
La règle est simple, on ouvre une accolade, la ligne suivante sera décalé vers la droite(une tab = 4 caractères), on ferme une accolade, on décale l'accolade vers la gauche et tout ce qui suis. 

Egalement, si une ligne est trop longue, on va a la ligne, et décalons d'une ligne vers la droite, une fois l'instruction finie, on redécale vers la gauche.

Dans le cas d'un switch, le break doit s'aligner avec le case 42: tout ce qui est entre case et break sera indenté.

Merci de mettre un espace avant chaque accolades, oui je sais je suis psychorigides, mais c'est moche sinon

``` C++
class MaSuperClasse {
public: 
    MaSuperClasse();
    int method();
private:
    int _test;
    QString _machin;
    double _chose;
}

MaSuperClasse::MaSuperClasse(int test, QString machin, double chose) {
    _test = test;
    _machin = machin;
    _chose = chose;
}

MaSuperClasse::method() {
    qDebug() << "Hello World";
   
    switch(yatta) {
        case 42:
           // ^^
           break;
        case 1337:
           // ...
           break;
        default: 
           //
    }
}
```

## Les accolades
Les accolades ouvrante sont positionnés à la fin de la ligne demandant une accolade (`switch`, `if`, `class`, `else`, `else if`, ...)

Les accolades fermantes sont positionnés une ligne après la dernière instruction. (avec une désindentation)
Les `else` et `else if` se mettent sur la même ligne que l'accolades fermante.

``` C++
int superMethod(void) {
    if(true) {
        // bla bla
    } else if(false) {
        // bla bla 
    } else {
       //instruction
} 
```

## Les types
Pour les types, au maximum, il vaut mieux privilégier les classes de Qt plutôt que les Types C++, autrement dit, on va utiliser les types suivants(c'est facile, ça commence pas un Q :) ) : 

* Primitives : `int`, `double`, `char`, `unsigned`, `bool`, …
* `QString`, `QVariant`, `QNumber`, `QDate`, `QTime`, `QDateTime`
* Collections : `QList<Type>`, `QSet<Type>`, `QStack<Type>`, `QQueue<Type>`, `QLinkedList<Type>`, `QVector<Type>`, `QMap<Type1, Type2>` …

Je vous ferais p'têtre un wiki sur les types cool en Qt… Mais sinon la doc est vraiment très bien fait ! Au pire, c'est assez intuitif « je veux une pile… Ça commence par Q. Comment on dit pile ? Stack ? Ah ben `QStack`. »

## Les bonnes pratiques

### Le mot clé `const`
Dès que vous pouvez… hop un `const`.

Autrement dit : si vous ne modifié jamais un paramètre, un attribut, une variable où que sait-je, on met un const. Ça permet de n'avoir aucune ambiguïté, c'est clair, et quelqu'un qui utilise la méthode sait que le paramètre ne serait pas modifié.

### Le mot clé `void`
Une méthode ne contenant aucun paramètre *doit* contenir void, c'est comme ça.

``` C++
void aSuperMethod(void);
```

### Longueur du code
Une ligne ne doit pas excéder 100 charactères, une méthode ne doit pas excéder 60 lignes, un fichier doit être assez court… Mais ça on verra sur le moment ;-)

## Conventions des composants graphiques
| Element  | Préfix |
|----------|--------|
| Combo    | cb  |
| Menus    | mn  |
| LineEdit | le  |
| Buttons  | btn |
| Table    | tbl |
| Label    | lb  |
| TextEdit | te  |
| Tree     | tr  |
| Dock     | dck |
| Checkbox | chk |
| WIdget   | wdg |


## Conventions de documentation
### Pour une classe
``` C++
/**
 * @author Nom de(s) la personne ayant programmé la classe sous la forme: Prénom Nom
 * @brief The MaClass class (généré automatiquement) Role de la classe 
 */
```
### Pour un attribut ou une méthode
``` C++
/**
 * @brief MaClass::maMethode Ce que fait la méthode
 * @see [optionnelle] Si cela fait référence à une autre méthode/classe/objet alors on écrit le nom de cette
 * méthode/classe/objet
 * @param parametre1 Brève description du paramètre attendu et de ce qu'il représente 
 * @param parametre2 ...
 * @param parametreN ...
 * @return ce qui est retourné
 */
```
### Remarques
On peut utiliser les balises HTML pour la documentation. Par exemple, dans @brief si on a une méthode addCustomer(int id), sa description pourrait être: 
``` C++
/**
 * @brief Customer::addCustomer Ajoute un nouveau client 
 *  possédant l'identifiant <i>id</i>". 
 */
```
On utilisera alors comme convention:
    - Pour un parametre "pParam" passé en parametre: 
``` C++
/**
 * ... <i>pParam</i>
 */
```
    - Pour le nom d'une classe "MaClass":
``` C++
/**
 * ...<b>MaClass</b>
 */
``` 
Attention: éviter les accents dans la documentation (Par exemple, ça sera @author Cedric Rohaut et non Cédric Rohaut)