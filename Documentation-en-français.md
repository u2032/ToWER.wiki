
# ToWER

ToWER est un logiciel de gestion de tournoi qui vous permet de gérer un tournoi facilement en vous proposant plusieurs modes d'appariement et en calculant pour vous les résultats du tournoi. Il a été conçu pour être adapté à tout type de tournoi : de jeux de société, de sport, etc.

## Installation

Pour installer le logiciel, rien de plus facile : il vous suffit d'executer l'installeur fournit après chaque nouvelle version du logiciel sur la page : https://github.com/u2032/ToWER/releases

L'installeur est disponible pour Windows, MacOS, et Linux. 

## Gestion des joueurs

Le logiciel se divise de deux grandes parties : La gestion des joueurs et la gestion des tournois.

Dans la première partie, vous pouvez enregistrer les informations d'un joueur (nom, prénom, date de naissance et nationalité) qui vous permettront par la suite d'inscrire ces joueurs plus facilement dans un tournoi.

Chaque joueur créé possède un numéro unique qui permet de l'identifier.

## Gestion des tournois

Dans la gestion des tournois, vous pourrez voir les tournois en cours ou terminé et aussi créer un nouveau tournoi. Une fois un tournoi créé, vous pouvez l'afficher pour le gérer. 

Un tournoi passe par 4 phases : la configuration, l'inscription des joueurs, le déroulement du tournoi, la clôture.

### Configuration

Dans la première phase, vous devez configurer les informations du tournoi : son nom, la date et l'adresse de son déroulement, ainsi que sa configuration :

* Le type de tournoi : local, départemental, national, ...
* La taille des équipes : le nombre de joueurs par équipe 
* La durée des rondes : durée des matchs en minutes à chaque ronde
* Le mode d'appariement : 
  * [Rondes Suisse](https://fr.wikipedia.org/wiki/Syst%C3%A8me_suisse)
  * [Elimination directe](https://fr.wikipedia.org/wiki/Tournoi_%C3%A0_%C3%A9limination_directe)

### Inscription des joueurs

Une fois le tournoi configuré, et notamment le nombre de joueurs par équipe, vous pouvez commencé les inscriptions des équipes au tournoi. Pour chaque équipe inscrite, vous devez renseigner les joueurs et optionnellement un nom d'équipe (sinon le nom du premier joueur, considéré en quelques sorte comme capitaine, sera utilisé)

Une équipe peut être marquée comme inactive, auquel cas elle apparaît comme inscrite au tournoi mais ne participera plus à aucun match. Cela peut-être utile lorsqu'une équipe souhaite abandonner le tournoi en cours.

