# Contrepoint

Contrepoint situe les partis politiques français sur un axe gauche-droite, à
partir de sources publiques, et affiche **trois mesures indépendantes côte à
côte** plutôt qu'un chiffre unique :

- ce que **votent** les députés de chaque groupe à l'Assemblée nationale ;
- ce qu'en disent les **politologues**, dans une enquête d'experts internationale ;
- la case que leur attribue l'**administration**, la « nuance » du ministère de l'Intérieur.

Chaque nombre affiché est un calcul refaisable par n'importe qui depuis les
fichiers publics d'origine, daté, avec sa preuve attachée.

> Statut : **conception**. Aucun code de produit n'est implémenté. Les chiffres
> cités dans ces pages ne sont pas des estimations : ils viennent de mesures
> réellement exécutées sur les archives publiques, hors pipeline, dont le
> protocole et les commandes sont consignés dans le dépôt. Le dépôt contient la
> méthode, la feuille de route et les arbitrages.

## Ce que l'outil ne fait pas

- **Il ne juge personne.** Ni parti, ni député, ni média. Il mesure des
  positions, il n'apprécie pas la qualité de qui que ce soit.
- **Il n'existe aucune note de fiabilité**, de crédibilité ou de véracité — ni à
  l'écran, ni dans les fichiers internes. Aucun axe dont un pôle serait une
  insulte n'existe dans le projet, et il n'en existera pas.
- **Il ne fait jamais la moyenne des trois mesures.** Quand elles divergent,
  l'écart est précisément ce qu'il y a à voir.
- **Il n'affiche aucun député individuellement.** Les votes des députés servent
  au calcul, mais la discipline de vote est telle qu'un chiffre pour un député
  isolé mesurerait surtout son taux de présence.
- **Aucun texte n'est rédigé par une machine.** Pas de résumé, pas de synthèse,
  pas de commentaire.

## Où aller ensuite

| Si vous voulez… | Allez à |
|---|---|
| comprendre l'outil sans rien connaître au sujet | **[[Comprendre-le-projet]]** — commencez ici |
| savoir comment les nombres sont calculés | [[Methode]] |
| savoir ce que le projet s'interdit, et pourquoi | [[Contraintes-de-publication]] |
| voir comment le logiciel est construit | [[Architecture]] |
| savoir ce qui est fait et ce qui vient | [[Feuille-de-route]] |
| signaler une erreur ou proposer une correction | [[Contribuer]] |

Le code, les données et la documentation qui fait foi vivent dans le dépôt :
<https://github.com/bourbask/contrepoint>.
