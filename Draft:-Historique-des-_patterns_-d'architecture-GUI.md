# Les origines : _Model-View-Controller_ (MVC)

* Années 1970 : applications à complexité croissante, mauvaises maintenabilité et extensibilité
* Besoin d'une meilleure approche
* 1979 : Trygve Reenskaug, travaillant sur **Smalltalk-79** (ou **Smalltalk-80**) au **Xerox Palo Alto Research Center**, invente le concept,
afin de structurer une interface graphique permettant à l'utilisateur d'intéragir avec des données
* l'une des premières approches visant à concevoir suivant la notion de "responsabilité" https://wiki.c2.com/?ModelViewControllerHistory
* _pattern_ pour faire des UI réactives : une **VIEW**, pour se rafraîchir, s'"abonne" aux événements émis par un **MODEL**, déclenchés par un **CONTROLLER**  
**User** ->sees-> **VIEW** ->subscribes to-> **MODEL** <-manipulates<- **CONTROLLER** <-uses<- **User**
* Un _pattern Observer_ qui ne dit pas encore son nom ? [retrouver l'article de Reenskaug et Coplien sur l'architecture DCI à ce sujet]

## ATTENTION
De nombreux _frameworks_ HTTP (Spring MVC, Ruby on Rails, Django etc) se disent MVC, mais c'est de la connerie.
https://www.tripled.io/08/11/2017/mvc-architecture/. De micro, c'est passé à macro.

## Variations :
- 1987 : _Presentation-Abstraction-Control_ (PAC)
- 1996 : _Model-View-Presenter_ (MVP)
- 2000 : _Model-View-Controller_ hiérarchique (HMVC)
- 2005 : _Model-View-ViewModel_ (MVVM)
- ??? : _Model-View-Presenter-ViewModel_ (WTF)
- 2012 : **Elm** et la _Elm Architecture_ (*Model-View-Update*)
  - différence fondamentale avec le MVC : le seul moyen de changer l'état applicatif est d'envoyer des messages à l'update tandis qu'en MVC, **BLA BLA BLA...**

# Facebook et le MVC

## "MVC does not scale" : vraiment ?

Le souci : la bidirectionnalité

## Une première solution : le _pattern_ **Flux**

### La notion de _store_

### L'influence de l'architecture **Elm**

### Les limitations de **Flux**

## Une meilleure solution : Redux

### Motivations et différences par rapport à **Flux**

### **Redux** et **React**

### **Redux** en tant que _pattern_

### Les ingénieurs chez Facebook avaient-ils mal compris le MVC ?
https://rangle.io/blog/how-react-and-redux-brought-back-mvc-and-everyone-loved-it
* controller <-> reducer
* model <-> store + state
* view <-> view



Peut-être pas dire que Facebook a mal compris : notion galvaudée ?
Faire court
Contacter les personnes ?