# Test Opt-In automobile

Démonstration indépendante d’un parcours de demande d’informations pour un
véhicule d’occasion.

Le projet compare quatre formulaires visuellement identiques et complets. Seule
la manière de recueillir le consentement change :

1. Sans opt-in et sans choix de canal.
2. Avec un opt-in téléphonique unique.
3. Avec trois opt-in distincts : téléphone, SMS et e-mail.
4. Avec trois préférences de réponse, mais sans opt-in juridiquement complet.

## Objectif

Montrer qu’un lead peut être correctement créé et transmis au CRM tout en
restant inexploitable sur certains canaux si la preuve de consentement est
absente ou incomplète.

Chaque scénario comprend un volet interactif « Avant / Après / Adaptation » qui
explique :

- les données collectées avant l’envoi ;
- ce que le système peut réellement activer après l’envoi ;
- la modification concrète à apporter au formulaire.

Les coordonnées fictives de Nicolas Tessier sont préremplies pour permettre une
démonstration immédiate. Les cases réagissent au clic et la confirmation affiche
le résultat précis produit par les choix effectués.

## Consulter la démonstration

Ouvrir `index.html` dans un navigateur, puis sélectionner l’un des quatre
scénarios.

Le projet utilise uniquement HTML et CSS. Aucun formulaire ne transmet de
données et aucun lead réel n’est créé.

## Responsive

L’interface est adaptée aux principaux formats :

- ordinateur ;
- iPad portrait et paysage ;
- iPhone et autres écrans mobiles.

## Avertissement

Ce projet est un démonstrateur pédagogique. Les textes proposés doivent être
validés par un DPO ou un conseil juridique avant toute utilisation en
production.
