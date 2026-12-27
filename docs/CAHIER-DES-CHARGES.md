# Éteins le soleil — Cahier des charges

> Document de référence consolidé. Les décisions confirmées sont considérées comme validées ; les valeurs d'équilibrage et quantités de contenu pourront être ajustées pendant les tests.

- **Type :** jeu solo de gestion, progression, exploration et simulation 3D
- **Plateforme :** navigateur PC
- **Publication :** GitHub Pages
- **Technologie :** JavaScript et Three.js
- **Rendu :** cartoon 3D simple et léger, style low-poly
- **Commandes :** clavier et souris
- **Progression :** campagne avec une véritable fin
- **Sauvegarde :** automatique dans le navigateur

---

## 1. Vision du jeu

En 2070, la température terrestre est devenue insupportable. L'humanité lance un projet démesuré : envoyer un volontaire sur le Soleil afin de l'éteindre progressivement.

Le joueur accepte cette mission, signe un contrat sur Terre, puis part à bord d'une fusée. Grâce à une combinaison expérimentale et à des matériaux futuristes conçus spécialement pour l'opération, il peut survivre à la chaleur et marcher sur la surface solaire telle qu'elle existe dans la fiction du jeu.

La mission commence avec un simple verre d'eau. Le joueur doit remplir son verre, arroser une petite portion du Soleil, retourner se ravitailler et recommencer. Il achète ensuite de meilleurs récipients, construit des machines, déploie des robots et utilise des véhicules capables d'éteindre le Soleil sur leur passage.

Le contraste entre l'immensité de la mission et les moyens ridicules du début constitue le ressort humoristique principal.

### Objectifs d'expérience

- Faire ressentir une progression très visible, du verre d'eau aux installations industrielles.
- Donner envie d'explorer un monde immense et continu.
- Récompenser chaque petite action et les grands objectifs.
- Faire évoluer visuellement le Soleil et la Terre au fil de la campagne.
- Construire une expérience accessible, lisible et fluide dans un navigateur.

## 2. Début de la campagne et narration

### 2.1 Cinématique d'introduction

1. Présentation de la Terre en 2070 et de la situation climatique.
2. Le joueur est convoqué par les responsables du programme.
3. La mission lui est expliquée : éteindre le Soleil pour sauver l'humanité.
4. Le joueur signe un contrat officiel, avec une mise en scène pouvant être humoristique.
5. Il rejoint la fusée.
6. Décollage et court voyage spatial.
7. Arrivée sur le Soleil et découverte de la plateforme de départ.

Les cinématiques restent courtes et peuvent être passées après une première visualisation.

### 2.2 Fiction technologique

La combinaison, les outils, les récipients, les machines et les véhicules utilisent des matériaux et technologies expérimentaux capables de fonctionner dans l'environnement solaire fictif du jeu. Cette prémisse relève de la science-fiction et ne cherche pas à représenter les conditions physiques réelles du Soleil.

Le joueur marche bien sur la surface du Soleil dans l'univers du jeu. Le QG est construit physiquement sur cette surface : ce n'est pas une station en orbite.

## 3. Boucle de gameplay principale

1. Se ravitailler en eau au QG ou auprès d'un véhicule de ravitaillement.
2. Se déplacer jusqu'à une portion du secteur choisi.
3. Viser et arroser manuellement la surface.
4. Observer la transformation visuelle de la portion éteinte.
5. Recevoir immédiatement de l'argent.
6. Continuer jusqu'à épuisement du récipient.
7. Revenir se ravitailler, ou utiliser un point de ravitaillement mobile si disponible.
8. Dépenser l'argent en améliorations.
9. Terminer les portions du secteur pour recevoir une récompense supplémentaire.
10. Débloquer de nouvelles possibilités et poursuivre la campagne.

Le joueur choisit librement où arroser dans les zones accessibles. Il n'est pas forcé de suivre un chemin unique pour éteindre chaque portion.

## 4. Le monde solaire

### 4.1 Terrain

- Monde ouvert immense, continu et explorable.
- Aucun écran de chargement entre les secteurs.
- Déplacements possibles dans toutes les directions.
- Chemins, passages et raccourcis pour relier les zones.
- Les véhicules améliorent fortement les déplacements.
- Les secteurs sont des subdivisions de gestion et de progression, pas des niveaux séparés.

Le monde doit donner une impression d'échelle. Les chemins, véhicules, points de ravitaillement et améliorations de déplacement apporteront progressivement des solutions aux longues distances.

### 4.2 Secteurs

- Le Soleil est découpé en secteurs de taille identique.
- Chaque secteur possède un état : non commencé, en cours ou terminé.
- Chaque secteur dispose d'une progression en pourcentage.
- Les secteurs terminés accordent une récompense supplémentaire.
- Des objectifs bonus peuvent être associés à certains secteurs.

Le nombre total de secteurs, leur disposition et la surface exacte de chacun seront définis dans le plan de production et équilibrés pour la campagne.

### 4.3 Transformation visuelle

Chaque portion arrosée évolue visuellement. La zone touchée perd progressivement son apparence brûlante et adopte une apparence refroidie, plus sombre et distincte.

La transformation doit rester lisible à distance et depuis le globe du QG. Le rendu peut utiliser des textures, couleurs, effets et niveaux de détail plutôt que de multiplier les objets 3D.

## 5. QG

Le QG est un seul grand bâtiment construit sur la plateforme de départ, elle-même installée sur la surface du Soleil. Il est composé de plusieurs salles spécialisées.

### 5.1 Espaces fonctionnels

- **Approvisionnement en eau :** remplir le récipient et gérer les réserves.
- **Boutique d'équipement :** acheter et améliorer les outils et récipients.
- **Atelier :** débloquer, acheter et améliorer les machines.
- **Centre robotique :** gérer les robots et leurs tâches.
- **Garage :** acheter, sélectionner et améliorer les véhicules.
- **Centre de mission :** consulter les objectifs principaux et secondaires.
- **Salle de contrôle :** consulter les statistiques et l'état global de la mission.

Ces espaces sont des zones du même bâtiment, pas des menus sans lien avec le monde. Les interactions peuvent ouvrir des interfaces dédiées tout en gardant le QG comme lieu physique.

### 5.2 Globe central

Un globe ou hologramme central constitue le point de suivi principal de la mission. Il représente les secteurs du Soleil et indique :

- les secteurs non commencés ;
- les secteurs en cours ;
- les secteurs terminés ;
- le pourcentage de progression de chaque secteur ;
- le pourcentage global d'extinction.

Le globe permet de sélectionner un secteur et d'obtenir ses informations sans remplacer l'exploration libre.

## 6. Eau et équipements manuels

### 6.1 Eau

- L'eau est une ressource illimitée dans l'économie générale du jeu.
- Le joueur doit tout de même retourner au QG pour remplir son récipient.
- Des véhicules peuvent transporter de l'eau et servir au ravitaillement.
- L'eau n'est pas une ressource à collecter ou à vendre.
- Le remplissage est une contrainte de gameplay et un élément de la progression.

### 6.2 Récipients

Progression de départ envisagée :

1. Verre : capacité très faible, équipement initial.
2. Récipient amélioré ou bouteille.
3. Seau : capacité supérieure.
4. Réservoirs portatifs et équipements spécialisés.

La liste exacte, les capacités et les prix seront équilibrés pendant les tests. Chaque amélioration doit apporter un gain perceptible.

### 6.3 Arrosage

- Le joueur vise avec la souris.
- Il choisit librement la portion accessible à arroser.
- La quantité d'eau utilisée détermine la surface éteinte.
- Le retour visuel est immédiat.
- L'argent est crédité dès qu'une portion est éteinte.
- Une portion déjà éteinte ne peut pas rapporter une seconde fois.

## 7. Économie et récompenses

### 7.1 Revenus

Le joueur gagne de l'argent en éteignant des portions du Soleil.

Trois types de récompenses sont prévus :

- **Récompense immédiate :** argent gagné pour chaque portion éteinte.
- **Récompense de secteur :** bonus lorsque l'intégralité d'un secteur est terminée.
- **Objectifs bonus :** récompenses supplémentaires pour des objectifs facultatifs ou des défis.

### 7.2 Dépenses

L'argent sert notamment à acheter :
- des récipients plus performants ;
- des outils et accessoires ;
- des améliorations de combinaison ;
- des machines ;
- des robots ;
- des véhicules ;
- des améliorations de QG et de logistique.

L'équilibrage doit maintenir une progression régulière : le joueur doit sentir que chaque session le rapproche d'une amélioration intéressante.

## 8. Machines, robots et véhicules

### 8.1 Machines fixes

Les machines automatisent l'extinction sur une zone définie. Elles peuvent nécessiter un ravitaillement en eau, être améliorées et, selon leur catégorie, être déplacées.

Chaque machine possède une fonction compréhensible, une portée, une cadence et une capacité clairement visibles.

### 8.2 Robots

Les robots prennent en charge une partie du travail répétitif. Ils peuvent être affectés à des tâches et travailler dans les zones accessibles.

La gestion doit rester simple : affecter une zone ou une mission, vérifier leur état, leur ravitaillement et leur efficacité. Les robots ne doivent pas exiger une microgestion permanente.

### 8.3 Véhicules

Les véhicules ont deux fonctions principales :
- accélérer les déplacements sur le terrain ;
- transporter de l'eau et/ou éteindre le Soleil pendant leur passage.

Certains véhicules pourront être spécialisés dans le transport, d'autres dans l'extinction. La conduite est assurée par le joueur au clavier et à la souris. Des véhicules autonomes pourront compléter la progression.

### 8.4 Automatisation et performance

Le nombre d'objets actifs doit rester maîtrisé. Les robots et machines doivent utiliser des comportements efficaces, sans calculer inutilement chaque détail à chaque image. Les tâches automatiques peuvent être simulées à intervalles réguliers lorsque le joueur est loin.

## 9. Température terrestre

L'extinction du Soleil a une conséquence visible sur Terre : la température diminue progressivement à mesure que le joueur éteint des portions.

La température est une statistique majeure de la campagne. Elle évolue en fonction de la progression globale et peut être présentée dans le QG, les interfaces et certaines cinématiques.

La relation entre surface éteinte et température doit être définie par une courbe de progression contrôlée pour rendre les changements perceptibles et cohérents.

## 10. Missions et campagne

Le jeu propose une campagne solo avec une véritable fin.

Elle combine :
- un objectif principal : éteindre entièrement le Soleil ;
- des objectifs de secteurs ;
- des objectifs bonus rémunérés ;
- des déblocages d'équipements et de technologies ;
- des étapes narratives et cinématiques aux moments importants.

La campagne guide le joueur sans supprimer sa liberté d'exploration. Les objectifs peuvent recommander un secteur ou une amélioration, mais le joueur conserve autant que possible le choix de son activité.

La fin de campagne montre les conséquences de la mission sur Terre et conclut l'histoire. Les conditions exactes de fin seront établies lors du découpage de la campagne.

## 11. Statistiques

Toutes les statistiques suivantes sont prévues :

- temps de jeu total ;
- surface totale éteinte ;
- pourcentage d'extinction du Soleil ;
- argent gagné ;
- argent dépensé ;
- nombre de machines possédées et installées ;
- nombre de robots ;
- nombre de véhicules ;
- température actuelle de la Terre.

Les statistiques sont accessibles depuis le QG et une interface de suivi. Les valeurs importantes apparaissent aussi dans le globe central.

## 12. Direction artistique et audio

### 12.1 Graphismes

- 3D cartoon simple et légère.
- Style low-poly cohérent.
- Couleurs franches et contrastées.
- Silhouettes lisibles pour les équipements, machines et véhicules.
- Effets visuels visibles pour l'eau et le refroidissement, mais raisonnables en coût graphique.
- Interface claire, moderne et lisible.

Le jeu privilégie la cohérence artistique et la fluidité plutôt que le photoréalisme.

### 12.2 Audio

Prévoir :
- ambiance sonore du Soleil et du terrain ;
- sons d'arrosage et de refroidissement ;
- sons distincts pour les récipients ;
- sons des machines, robots et véhicules ;
- sons d'achat et de récompense ;
- musiques de QG, d'exploration et de cinématique.

Les sons renforcent le côté absurde et satisfaisant du jeu sans devenir répétitifs.

## 13. Commandes et ergonomie

Commandes de base prévues :

- **Z / Q / S / D** ou **W / A / S / D** selon la disposition du clavier : déplacement ;
- **Souris :** orientation de la caméra et visée ;
- **Clic gauche :** arroser ou interagir selon le contexte ;
- **E :** interaction contextuelle ;
- **Maj :** courir, si cette action est activée ;
- **Échap :** ouvrir le menu ou fermer une interface.

Les commandes doivent être configurables si cela reste raisonnable pour la première version. L'interface rappelle les commandes utiles.

## 14. Interface et menus

Écrans et interfaces à prévoir :

- menu principal ;
- nouvelle partie et reprise ;
- paramètres ;
- interface de jeu (HUD) ;
- jauge d'eau ;
- argent et progression ;
- indicateur de secteur ;
- carte/globe de mission ;
- boutique et améliorations ;
- interfaces des machines, robots et véhicules ;
- statistiques ;
- objectifs et missions ;
- pause et sauvegarde.

L'interface est pensée pour un écran PC, avec une hiérarchie visuelle claire et sans encombrer la vue à la première personne.

## 15. Caméra et expérience de jeu

Le jeu est conçu à la première personne. Le joueur voit ses mains ou son équipement lorsqu'il utilise un récipient ou un outil. La caméra doit être fluide, confortable et éviter les mouvements brusques.

Le monde reste continu entre les secteurs. Le QG et les équipements sont intégrés à l'environnement et accessibles en se déplaçant réellement.

## 16. Choix techniques

### 16.1 Plateforme et déploiement

- Jeu jouable directement dans un navigateur PC.
- Hébergement statique sur GitHub Pages.
- Aucun serveur de jeu obligatoire pour le mode solo.
- Aucun compte obligatoire pour commencer à jouer.

### 16.2 Technologies

- **JavaScript** pour la logique.
- **Three.js** pour le rendu 3D.
- **HTML et CSS** pour l'interface.
- **WebGL 2** comme base de rendu visée pour la compatibilité.
- Étudier WebGPU uniquement si son adoption apporte un gain réel et ne compromet pas l'accessibilité.

### 16.3 Architecture du projet

Le projet doit être organisé en plusieurs fichiers et modules, et non dans un fichier unique géant. Séparer au minimum :
- initialisation et boucle du jeu ;
- scène, caméra et rendu ;
- joueur et contrôles ;
- monde, terrain et secteurs ;
- eau, arrosage et refroidissement ;
- économie et progression ;
- QG et interfaces ;
- machines, robots et véhicules ;
- missions et statistiques ;
- sauvegarde et paramètres ;
- audio et effets visuels.

L'architecture doit rester compréhensible et permettre d'ajouter des fonctionnalités sans devoir réécrire tout le jeu.

### 16.4 Optimisation

Le jeu doit être conçu pour fonctionner sur des PC courants dans un navigateur moderne.

Prévoir :
- géométrie réutilisée et instanciée lorsque possible ;
- niveaux de détail selon la distance ;
- frustum culling et gestion des objets hors champ ;
- textures et modèles optimisés ;
- limitation des lumières dynamiques et des effets coûteux ;
- gestion du nombre d'objets actifs ;
- chargement progressif des ressources ;
- options graphiques pour adapter la qualité ;
- mesure régulière des performances sur des machines modestes.

L'objectif est une expérience fluide, pas une démonstration graphique coûteuse.

## 17. Sauvegarde et données

La progression est sauvegardée automatiquement dans le navigateur.

Les données à conserver comprennent :
- argent ;
- secteurs et portions éteints ;
- équipements débloqués et achetés ;
- machines, robots et véhicules ;
- améliorations ;
- missions et objectifs ;
- statistiques ;
- paramètres du joueur.

Prévoir un export et un import de sauvegarde afin que le joueur puisse transférer ou protéger sa progression. Une sauvegarde locale n'est pas automatiquement synchronisée entre navigateurs ou appareils.

Le système doit gérer les changements de version des données afin de ne pas rendre les anciennes sauvegardes inutilisables après une mise à jour.

## 18. Contenu de la première version

La première version publique visée est une version riche et déjà substantielle, et non une simple preuve de concept.

Elle doit comprendre au minimum :
- introduction et cinématique d'arrivée ;
- QG fonctionnel et ses espaces principaux ;
- monde ouvert et secteurs ;
- arrosage manuel et plusieurs récipients ;
- économie, achats et récompenses ;
- machines automatisées ;
- robots ;
- véhicules ;
- globe central ;
- missions et objectifs bonus ;
- température terrestre ;
- statistiques complètes ;
- campagne avec une conclusion ;
- sauvegarde automatique ;
- paramètres et options graphiques.

La quantité exacte de contenu sera fixée dans un plan de production détaillé. La priorité est de livrer des systèmes réellement fonctionnels, cohérents et testés plutôt que de multiplier les fonctionnalités inachevées.

## 19. Critères de qualité et validation

Le jeu pourra être considéré comme prêt pour une première publication lorsque :
- le joueur peut terminer l'introduction et commencer sa mission ;
- le déplacement et la caméra sont confortables ;
- l'eau peut être remplie et utilisée correctement ;
- une portion ne peut pas rapporter plusieurs fois la même récompense ;
- les secteurs affichent une progression correcte ;
- les récompenses immédiates et de fin de secteur fonctionnent ;
- les achats et améliorations sont correctement sauvegardés ;
- les machines, robots et véhicules exécutent leurs fonctions ;
- la température terrestre évolue en fonction de l'extinction ;
- le globe reflète fidèlement l'état du monde ;
- les statistiques sont cohérentes ;
- la campagne peut être terminée ;
- la sauvegarde résiste à un rechargement de page ;
- le jeu fonctionne sur GitHub Pages sans serveur privé ;
- les performances restent acceptables sur des PC modestes.

## 20. Principes de conception à respecter

1. Le joueur marche sur la surface du Soleil : le QG est construit dessus.
2. La combinaison et les équipements spéciaux rendent la mission possible dans la fiction.
3. L'eau est illimitée, mais le remplissage reste une mécanique.
4. Le joueur choisit librement où arroser dans les zones accessibles.
5. Les secteurs ont tous la même taille.
6. Chaque portion éteinte rapporte de l'argent.
7. Terminer un secteur rapporte un bonus.
8. Le Soleil se transforme visuellement et la température terrestre diminue.
9. Le monde est continu et explorable.
10. Le jeu reste un jeu solo jouable dans le navigateur, sans serveur obligatoire.
11. La progression va du travail manuel à l'automatisation industrielle.
12. La mission possède une véritable conclusion.

---

**Statut :** cahier des charges initial consolidé. Les décisions confirmées sont validées. Les détails d'équilibrage, les quantités de contenu et les paramètres de performance restent ajustables pendant la production et les tests.
