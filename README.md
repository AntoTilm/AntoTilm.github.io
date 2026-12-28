# Mes sites

Page d'accueil publiée sur https://antotilm.github.io/ : elle rassemble les liens vers tous mes sites. Chaque site y a ses couleurs, sa police et son annonce du jour.

- **Annonces du jour** : rien à tenir à jour, elles sont lues dans les sites eux-mêmes au chargement de la page.
  - Cuisine : un plat de saison parmi les recettes, prêt en une heure au plus du lundi au vendredi. La pastille « Courses » compte la liste en cours dans ce navigateur.
  - Œnologie : la prochaine date de `AGENDA` (`revisions-oenologie/js/programme.js`). La pastille « faite » apparaît quand la révision du jour est terminée.
  - Les Lames de Tymora : la première séance listée à l'accueil du site.
  - Films : le premier titre conseillé dans `films/donnees.js` qui n'a pas été coché dans ce navigateur.
  - Si un site ne répond pas ou change de forme, la phrase écrite dans `index.html` s'affiche à la place.
- **Ajouter un site** : copier une `<section class="monde">` dans `index.html`, changer le lien, le nom, les raccourcis et les couleurs (`--fond`, `--socle`), puis lancer `publier.bat` depuis `E:\Website`.
- **Voyages** : ajouter une ligne en haut de la liste « Historique » avec `data-debut` et `data-fin`. Le voyage s'affiche en haut de la page jusqu'à son dernier jour, puis redescend tout seul dans l'historique.
- **Filet de sécurité** : un site publié sur GitHub Pages mais oublié ici s'affiche quand même dans « Autres sites » (la page interroge l'API publique de GitHub). `data-ignorer` liste ceux à ne pas montrer : `oenologie` (ancienne version du carnet d'œnologie) et l'exercice Robbie Lens, publié deux fois.
- **Films** : `films/` dit quoi regarder ensuite, sans notes, sans dessins animés et sans spoiler. Les titres viennent du carnet privé « Nos films et séries » tenu sur Claude ; pour mettre la liste à jour, demander à Claude de régénérer `films/donnees.js`. « On regarde », « Déjà vu » et « Pas envie » sont gardés dans le navigateur de chacun. Le site est public : ni prénoms ni commentaires dedans.
- **Polices** : dans `polices/`, réduites aux caractères du français. Licences dans `polices/LICENCE.txt`.
