* journaux : id, titre, datedebut, datefin
* articles : id, jour, contenu, ajouteur_id, modifieur_id, auteur, ajoutdate, modifdate
* user : id, email, roles, password, lastname, firstname, link (= lien familial à maman)
* commentaires : id, auteur_id, comment, datecom
* likes : id, article_id, auteur_id, datelike
* migrations_version (nécessaire au fonctionnement et aux mises à jour).

![shéma BDD](https://zupimages.net/up/20/05/wcjz.png)