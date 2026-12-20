---
title: "Frigo solaire : réfrigérateur 12 V ou frigo ordinaire sur panneaux, que choisir hors réseau"
navTitle: "Frigo solaire"
metaTitle: "Frigo solaire : réfrigérateur 12 V ou frigo ordinaire"
metaDescription: "Frigo solaire hors réseau : réfrigérateur 12 V ou frigo ordinaire sur un petit système solaire. Calculez panneaux et batterie depuis votre étiquette."
primaryKeyword: "frigo solaire"
secondaryKeywords: "réfrigérateur solaire, congélateur solaire, panneau solaire pour frigo, consommation frigo kwh"
publishedDate: "2026-12-20"
tag: "Guides solaires"
subtitle: "Un frigo solaire, c'est soit un réfrigérateur conçu pour fonctionner en 12 ou 24 V continu, branché directement sur une batterie, soit un frigo ordinaire en 230 V alimenté par un petit système..."
canonical: "https://cherguisolaire.com/blog/frigo-solaire/"
faq:
  - question: "Un frigo solaire fonctionne-t-il la nuit ?"
    answer: "Oui, mais seulement grâce à une batterie qui a stocké l'énergie pendant la journée. Les panneaux ne produisent rien la nuit. La taille de la batterie dépend de la consommation de votre frigo et du nombre de nuits ou de jours couverts que vous voulez tenir."
  - question: "Puis-je brancher mon frigo actuel sur des panneaux solaires ?"
    answer: "Oui, avec un onduleur et une batterie, installés par un professionnel qualifié. Le point à vérifier est la puissance de crête de l'onduleur, car le compresseur tire un courant plus fort au démarrage qu'en marche normale. Un frigo ne se raccorde pas directement à un panneau : le montage revient à l'installateur."
  - question: "Comment connaître la consommation de mon frigo en kWh ?"
    answer: "Regardez l'étiquette énergie collée à l'intérieur ou fournie avec la notice : elle donne le plus souvent des kWh par an. Divisez par 365 pour obtenir la consommation journalière. Dans la pratique, une porte ouverte souvent et une cuisine chaude font monter ce chiffre."
  - question: "Un congélateur solaire est-il plus difficile à alimenter qu'un frigo ?"
    answer: "Souvent oui, car le compresseur travaille plus longtemps pour maintenir une température plus basse. Un congélateur coffre rempli et ouvert rarement garde mieux son froid. Dans tous les cas, l'installateur doit partir de l'étiquette de votre congélateur, pas d'une valeur générique."
---
Un frigo solaire, c'est soit un réfrigérateur conçu pour fonctionner en 12 ou 24 V continu, branché directement sur une batterie, soit un frigo ordinaire en 230 V alimenté par un petit système solaire avec onduleur et batterie. Les deux marchent. Le bon choix dépend surtout de ce que vous avez déjà et de la distance entre le frigo et la batterie.

Le point de départ de tout calcul, c'est la consommation de votre frigo en kWh par jour. Elle est écrite sur son étiquette énergie, en kWh par an le plus souvent. Divisez par 365 et vous avez votre chiffre. Ensuite, on cherche de quoi le produire de jour et de quoi le tenir froid la nuit.

Cet article s'adresse à ceux qui vivent loin du réseau ou qui subissent des coupures : maison de ferme, douar, cabane, petit commerce. Il explique les deux familles d'appareils, le piège du démarrage du compresseur et un calcul d'exemple avec les données d'ensoleillement de PVGIS. Nous n'y donnons pas de prix de réfrigérateur : aucune des sources que nous avons relevées n'en publie.

## Les deux familles : réfrigérateur 12/24 V et frigo ordinaire en 230 V

### Le réfrigérateur à courant continu

Il est fait pour être relié à une batterie de 12 ou 24 V, éventuellement via un régulateur de charge. Pas d'onduleur entre la batterie et le compresseur, donc pas de perte de conversion. Les modèles à compresseur à vitesse variable démarrent doucement et tirent peu de courant au démarrage.

Les limites sont pratiques. Ces appareils sont souvent de petite taille (coffre, glacière électrique, petit combiné). Le choix est plus réduit qu'en 230 V et les pièces se trouvent moins facilement. Si le frigo tombe en panne dans un douar loin de la ville, trouver un réparateur compte autant que la consommation.

### Le frigo ordinaire sur un petit système solaire

Vous gardez le frigo que vous avez, celui qui sort de la cuisine familiale, et vous ajoutez des panneaux, une batterie et un onduleur. L'avantage : un seul système peut alimenter aussi l'éclairage, la télévision, le chargeur du téléphone. L'inconvénient : l'onduleur consomme un peu pour lui-même et perd une part de l'énergie à la conversion, même quand le frigo est à l'arrêt.

C'est ici que le choix de l'onduleur compte. Notre article sur [l'onduleur hybride, réseau ou autonome](/blog/onduleur-hybride-reseau-autonome/) explique les différences entre les familles. Le détail du dimensionnement batterie et onduleur se trouve dans [l'article sur les batteries](/blog/batterie-onduleur/).

## Le piège du démarrage du compresseur

Un compresseur tire bien plus de courant à la mise en route qu'en marche normale. Ce pic dure une fraction de seconde, mais un onduleur trop juste peut se mettre en défaut au moment où le frigo démarre. Un onduleur trop juste est une cause classique de défaut sur un petit système.

Prenons un exemple, uniquement pour illustrer : un frigo dont l'étiquette indique une puissance de 100 W en marche peut demander plusieurs fois cette valeur au démarrage. L'onduleur doit donc être choisi sur sa puissance de crête, pas seulement sur sa puissance continue. C'est une ligne de la fiche technique que l'installateur doit lire avec vous.

Si vous pensez à un congélateur, le problème est le même et un peu plus marqué : le compresseur travaille plus longtemps. Un congélateur coffre, bien rempli et ouvert rarement, garde son froid longtemps. Une ouverture fréquente fait chuter le rendement.

## Calculer ce qu'il vous faut, avec un exemple

Cette méthode vaut pour les deux familles. Tout part de votre propre étiquette. Les chiffres ci-dessous sont un exemple, pas une donnée de marché.

### Étape 1 : la consommation journalière

Imaginons un frigo dont l'étiquette annonce 365 kWh par an. Cela fait 1 kWh par jour. En pleine chaleur, avec la porte ouverte souvent, un frigo consomme davantage que ce que l'étiquette annonce. Prenons donc 1,2 kWh par jour dans notre exemple.

### Étape 2 : les panneaux

PVGIS, l'outil de la Commission européenne, donne pour 1 kWc de panneaux, avec 14 % de pertes et une inclinaison optimale plein sud : environ 4,72 kWh par jour en moyenne à Casablanca, mais 3,93 kWh dans le mois le plus faible (décembre). À Tanger, le mois le plus faible (décembre aussi) descend à 3,42 kWh. Ces chiffres sont modélisés, avant encrassement par la poussière.

Calcul de principe pour un mois de décembre à Casablanca : 1,2 kWh divisé par 3,93 donne environ 0,31 kWc. À Tanger : 1,2 divisé par 3,42, soit environ 0,35 kWc. C'est le strict minimum sur le papier, sans aucune marge. L'installateur ajoute une marge pour les pertes du câblage, de l'onduleur, de la batterie et de la poussière, et pour les jours couverts.

Ce que ce calcul montre : un frigo seul ne demande pas une grosse installation en panneaux. Si vous voulez aussi l'éclairage, la télévision et la pompe du puits, le calcul change. Dans ce cas, un [petit système comme celui du kit solaire](/blog/kit-solaire-maroc/) ou une installation sur devis devient plus logique.

### Étape 3 : la batterie

Le frigo tourne aussi la nuit. Dans notre exemple, supposons qu'environ la moitié de la consommation tombe quand le soleil est couché, soit 0,6 kWh. Une batterie de 12 V et 150 Ah stocke 12 x 150 = 1 800 Wh, soit 1,8 kWh. Mais on n'utilise qu'une partie de cette capacité, et elle s'use plus vite si on la vide trop. Le reste reste en réserve pour les jours couverts.

Les batteries au plomb (gel, AGM) et au lithium ne se vident pas de la même façon : notre article [sur les types de batteries solaires](/blog/types-batterie-solaire/) détaille ces différences. Ici, retenez une idée : plus vous voulez tenir longtemps sans soleil, plus la batterie grossit.

## Comparer les deux solutions

| Critère | Réfrigérateur 12/24 V | Frigo ordinaire en 230 V |
|---|---|---|
| Onduleur nécessaire | Non | Oui, avec marge pour le démarrage |
| Pertes de conversion | Faibles | Plus élevées (onduleur) |
| Choix de modèles | Plus restreint | Très large |
| Réparation sur place | Parfois difficile | Pièces et réparateurs répandus |
| Autres appareils sur le même système | Peu pratique | Oui (éclairage, télévision, etc.) |
| Batterie | 12 ou 24 V, au plus près du frigo | Tension imposée par l'onduleur |

Aucune des deux colonnes n'est meilleure en soi. Un petit cabanon au bord d'un champ qui n'a besoin que d'un coffre à froid ira bien avec un modèle en 12 V. Une maison de ferme avec une cuisine équipée gardera son frigo et passera par un système à onduleur.

## Quelques exemples de situations

Prenons l'exemple d'une ferme près de Taroudant, loin du réseau, où la famille veut seulement garder le lait et les légumes. Un petit système avec un frigo en 12 V et une batterie proche du frigo suffit sur le papier. L'installateur confirmera en regardant le câblage et l'emplacement des panneaux.

Imaginons ensuite un petit commerce à Tanger, ouvert en journée, qui subit des coupures dans le quartier. Le frigo de boissons tourne surtout de jour, quand le soleil produit. Un système plus gros, avec un onduleur hybride, peut aussi couvrir la caisse et l'éclairage. Notre article sur [les coupures d'électricité](/blog/panneaux-solaires-coupure-courant/) explique pourquoi une installation raccordée sans batterie s'arrête quand le réseau tombe.

Prenons enfin un riad à Marrakech, avec un frigo en marche toute la journée en été et une cuisine à alimenter. Ici, le frigo n'est qu'un appareil parmi d'autres. On parle d'une installation sur devis, pas d'un montage sur mesure autour du seul frigo. Ces trois scénarios sont des illustrations anonymes, pas des clients.

## Ce que coûtent les composants, d'après ce que les vendeurs affichent

Nous n'avons relevé aucun prix de frigo solaire ni de réfrigérateur 12 V. Pour les autres composants, voici ce que des vendeurs affichaient en octobre 2026, à titre de repères (TVA non précisée par ces vendeurs) :

- EcoVolt, batterie gel 12 V 150 Ah : 2 500 DH
- Briconet, batterie gel 12 V 200 Ah (vendeur tiers) : 4 200 DH
- EcoVolt, panneau Jinko Tiger Neo N-type 555 W : 1 220 DH

Ces chiffres sont ceux d'un vendeur chacun, pas des prix moyens du marché, et ils ne sont pas des devis. Un devis écrit, avec les modèles exacts de panneau, de batterie et d'onduleur, reste la seule base fiable. Pour le contexte général des prix publiés, voyez [notre page sur les prix des panneaux solaires](/prix-panneaux-solaires-maroc/).

## Ce qu'il faut demander à l'installateur

Un frigo est un appareil qui ne doit pas s'arrêter : une panne de nuit, et la nourriture est perdue. Quelques questions à poser, par écrit, sur le devis :

- La puissance de crête de l'onduleur est-elle indiquée, et couvre-t-elle le démarrage du compresseur de votre frigo ?
- Combien de jours de nuages le système tient-il, selon les hypothèses de l'installateur ?
- Où la batterie sera-t-elle posée, et comment sera-t-elle ventilée ? Une batterie au chaud vieillit plus vite.
- Qui s'occupe du câblage et des protections ? Ce travail revient à un électricien qualifié, pas à vous.
- Si le système est raccordé au réseau, qui fait la déclaration au distributeur ? La loi 82-21 la demande avant les travaux pour les petites installations, avec un seuil de 11 kW selon le décret d'application, tel que rapporté par le cabinet Bird & Bird.

Demandez à l'installateur de vous dire ce qui s'applique à votre cas, que le système soit raccordé ou non. Vous pouvez aussi vérifier vous-même vos hypothèses d'ensoleillement sur [l'outil PVGIS](https://re.jrc.ec.europa.eu/pvg_tools/fr/).

Pour recevoir des devis écrits d'installateurs indépendants, vous pouvez remplir [le formulaire](/#contact) : un installateur indépendant visite, chiffre et contracte avec vous directement. Vous pouvez aussi appeler [le +212 5 22 00 00 00](tel:+212522000000). Précisez le modèle de votre frigo, son étiquette, et ce que vous voulez alimenter d'autre.

## Questions fréquentes

### Un frigo solaire fonctionne-t-il la nuit ?

Oui, mais seulement grâce à une batterie qui a stocké l'énergie pendant la journée. Les panneaux ne produisent rien la nuit. La taille de la batterie dépend de la consommation de votre frigo et du nombre de nuits ou de jours couverts que vous voulez tenir.

### Puis-je brancher mon frigo actuel sur des panneaux solaires ?

Oui, avec un onduleur et une batterie, installés par un professionnel qualifié. Le point à vérifier est la puissance de crête de l'onduleur, car le compresseur tire un courant plus fort au démarrage qu'en marche normale. Un frigo ne se raccorde pas directement à un panneau : le montage revient à l'installateur.

### Comment connaître la consommation de mon frigo en kWh ?

Regardez l'étiquette énergie collée à l'intérieur ou fournie avec la notice : elle donne le plus souvent des kWh par an. Divisez par 365 pour obtenir la consommation journalière. Dans la pratique, une porte ouverte souvent et une cuisine chaude font monter ce chiffre.

### Un congélateur solaire est-il plus difficile à alimenter qu'un frigo ?

Souvent oui, car le compresseur travaille plus longtemps pour maintenir une température plus basse. Un congélateur coffre rempli et ouvert rarement garde mieux son froid. Dans tous les cas, l'installateur doit partir de l'étiquette de votre congélateur, pas d'une valeur générique.
