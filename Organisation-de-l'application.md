**Documentation**

- [Home](https://github.com/Dragibus76/DaubeufJeremie_10_28072022/wiki) ([organisation application](https://github.com/Dragibus76/DaubeufJeremie_10_28072022/wiki/Organisation-de-l'application#organisation-de-lapplication) | [stack technique](https://github.com/Dragibus76/DaubeufJeremie_10_28072022/wiki/Organisation-de-l'application#stack-technique))
- Pages de l'application : [Connection](https://github.com/Dragibus76/DaubeufJeremie_10_28072022/wiki/Page-de-connexion) | [Tableau de bord](https://github.com/Dragibus76/DaubeufJeremie_10_28072022/wiki/Page-Tableau-de-Bord) | [Tâches](https://github.com/Dragibus76/DaubeufJeremie_10_28072022/wiki/Page-Tableau-de-Bord) | [Chat](https://github.com/Dragibus76/DaubeufJeremie_10_28072022/wiki/Page-Tableau-de-Bord) | [Calendrier](https://github.com/Dragibus76/DaubeufJeremie_10_28072022/wiki/Page-Tableau-de-Bord)

![](https://zupimages.net/up/23/21/c9hd.png)

### Organisation de l'application

L'application se compose pour l'instant d'une [page de connection](https://github.com/Dragibus76/DaubeufJeremie_10_28072022/wiki/page-de-connexion) menant à un [tableau de bord](https://github.com/Dragibus76/DaubeufJeremie_10_28072022/wiki/Page-Tableau-de-Bord). Une sidebar permet ensuite de naviguer entre le tableau de bord, un [calendrier](https://github.com/Dragibus76/DaubeufJeremie_10_28072022/wiki/Page-Tableau-de-Bord), la [liste des tâches](https://github.com/Dragibus76/DaubeufJeremie_10_28072022/wiki/Page-Tableau-de-Bord) et le [messagerie instantanée](https://github.com/Dragibus76/DaubeufJeremie_10_28072022/wiki/Page-Tableau-de-Bord) (chat). Deux types d'utilisateurs sont possibles, enseignants ou apprenants, les utilisateurs non enregistrés n'ont pas accès à l'application au delà de la page de connection.

### Stack Technique

Une première proposition de stack, à discuter avec le client en fonction du budget et des exigences en termes de fiabilité / disponibilité.

_Front end :_ Application React, possibilité de passer mobile facilement via React native, technologie moderne et facile de recruter. Je recommanderais TypeScript ou ReScript, pour un code plus fiable et maintenable. Tailwind CSS (et UI ?) pour le style. GraphQL pour communiquer avec le back end sans fetch toute l'API et typer statiquement les requêtes.

_Back end :_ Simple API qui va gérer plusieurs tables de la DB : utilisateurs (avec son profil, ses contacts, etc), tâches, événements... Relativement simple, peut-être fait dans la technologie qui plait le plus aux devs déjà dans l'équipe et sur laquelle on peut recruter facilement.

_Back end chat :_ Application Elixir pour profiter de la haute disponibilité et de la fiabilité de la VW BEAM de Erlang dans un langage moderne et une syntaxe Ruby-like. Potentiellement utiliser Phoenix / Phoenix Liveview pour le rendu.

_Database :_ PostGreSQL si Elixir. Stocke les données des deux back ends.