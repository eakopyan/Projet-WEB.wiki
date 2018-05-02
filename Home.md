Back End (serveur) : 
tables de données : MySQL, SQL pour créer les bases de données. 
génération des fichiers : Python (choisir entre Flask-TP1 ou Django-TP2) ou Javascript = pas d'importance entre les 2

Front End (client) : 
HTML5 + CSS 

Communication Front/Back :
Une partie architecture classique serveur Web : quand on clique sur un bouton, on charge une nouvelle page HTML : dans ce cas là, pas besoin de code côté client
Une partie architecture REST : quand on clique sur un bouton, on fait une requête au Back End, et la page affichée est modifiée dynamiquement. Dans ce cas là, y a du code côté client, obligatoirement en JS. 
On doit combiner les 2 parties, en commençant par la classique parce que c'est plus simple
ça ne pose pas de problème si le Back est en Pyhton et le Front en JS

Structure des tables de données : 
Faire des tables n-n
1 objectif par aliment
API Rest pour les aliments : je commence à taper mon aliment, des choix s'affichent, si mon aliment n'existe pas, il est créé dynamiquement.

Fonctionnalités du site WEB : 
On arrive sur une page de présentation trop belle, avec pleins de photos.
2 possibilités : créer un évènement ou consulter les évènements existants.
Si on consulte les évènements, y a une liste d’évènements qui s’affiche, et on peut rejoindre un évènement
Si on crée un évènement, on remplit un formulaire : nom, date, lieu, description, objectifs (dynamique en fonction du nombre d’utilisateurs).
Quand on s’inscrit à un évènement, on a plusieurs options à cocher (je bois/je ne bois pas d’alcool, mange/mange pas de viande, est-ce que je dors ou pas, covoiturage)
Prérequis : à rentrer dans la création de l’évènement (ex : si t’as la carte VA tu rentres, sinon tu rentres pas)
Filtres de recherche d’évènement 
