# PRD — Application de picks sportifs personnalisés

## 1. Objet du document

Ce document décrit le produit, son périmètre, ses fonctionnalités, ses règles métier et les besoins utilisateur associés.

Il ne fixe pas les choix de stack technique, d’architecture de déploiement, ni les décisions d’implémentation détaillées. Ces sujets doivent être traités dans des documents dédiés.

---

## 2. Résumé produit

Le produit est une application mobile d’aide à la décision dédiée aux paris sportifs, avec un point d’entrée initial sur la Ligue 1.

L’application ne permet pas de placer un pari. Elle accompagne l’utilisateur dans son analyse, lui propose des picks personnalisés, l’aide à composer des combinés, puis lui permet de suivre ses tickets et d’apprendre de son historique.

La valeur du produit repose sur quatre axes :
- réduction de la charge d’analyse manuelle,
- personnalisation des recommandations,
- explicabilité des picks,
- suivi et apprentissage à partir de l’historique.

---

## 3. Problèmes utilisateurs

Le produit répond aux difficultés suivantes :
- analyser manuellement chaque match prend du temps,
- les informations sont dispersées,
- les marchés sont nombreux et parfois difficiles à prioriser,
- la construction de combinés manque souvent de méthode,
- les utilisateurs ont peu de visibilité sur ce qui fonctionne réellement pour eux,
- les outils existants donnent souvent des recommandations peu personnalisées ou peu explicables.

---

## 4. Objectifs produit

### 4.1 Objectifs utilisateur
- Gagner du temps dans l’analyse pré-match.
- Recevoir des picks plus adaptés à ses préférences.
- Comprendre pourquoi un pick est recommandé.
- Construire plus facilement un combiné cohérent.
- Suivre ses tickets et mieux comprendre ses résultats.

### 4.2 Objectifs produit
- Proposer une expérience crédible, claire et personnalisée.
- Structurer un MVP discipliné autour de la Ligue 1.
- Poser un socle fonctionnel extensible à d’autres championnats plus tard.

---

## 5. Périmètre produit

### 5.1 Périmètre initial
Le MVP couvre exclusivement :
- la Ligue 1,
- les marchés principaux,
- l’onboarding utilisateur,
- les recommandations de picks,
- la création de combinés,
- le suivi de tickets,
- l’historique et le feedback utilisateur,
- une première couche de personnalisation.

### 5.2 Marchés du MVP
- 1X2,
- BTTS,
- Over/Under 2.5,
- Double chance.

### 5.3 Hors périmètre
- prise de pari dans l’application,
- recommandation de bookmakers,
- autres championnats,
- fonctionnalités communautaires,
- marchés avancés comme les buteurs,
- promesse de performance ou de gain.

---

## 6. Principes produit

### 6.1 L’application conseille, elle ne parie pas
Le produit aide à la décision. L’utilisateur garde toujours la main sur sa sélection finale.

### 6.2 La crédibilité est un pilier
Les recommandations doivent être compréhensibles, cohérentes et soutenues par des éléments visibles.

### 6.3 Donner du sens est une exigence
Un pick ne doit pas être proposé sans justification intelligible.

### 6.4 La personnalisation est centrale
Le produit doit prendre en compte à la fois les préférences déclarées et les comportements observés.

---

## 7. Rôle du contexte dans le produit

Le produit doit contextualiser les picks afin de renforcer leur lisibilité et leur crédibilité.

Les éléments de contexte peuvent inclure, selon disponibilité et pertinence :
- dynamiques récentes,
- tendances offensives et défensives,
- météo,
- blessures,
- suspensions,
- fatigue,
- compétitions européennes,
- changement d’entraîneur,
- mercato,
- contexte institutionnel ou financier du club si cela a un impact crédible sur l’environnement du match.

Le produit ne doit pas surcharger l’utilisateur. Le contexte doit être hiérarchisé, sélectionné avec discernement et présenté de manière compréhensible.

---

## 8. Rôle de l’IA dans le produit

### 8.1 Ce que l’IA doit faire
- personnaliser les picks proposés,
- adapter les recommandations au profil utilisateur,
- aider à prioriser certains marchés,
- expliquer les picks avec un langage clair,
- proposer des combinés selon un niveau de risque,
- générer des feedbacks basés sur l’historique.

### 8.2 Ce que l’IA ne doit pas faire
- promettre des résultats,
- remplacer entièrement le jugement utilisateur,
- fonctionner comme une boîte noire opaque,
- agir comme un moteur de pari automatique.

---

## 9. Cibles utilisateurs

### 9.1 Cible principale
Parieurs sportifs réguliers qui veulent gagner du temps dans leur analyse et recevoir des suggestions plus cohérentes avec leurs habitudes.

### 9.2 Cible secondaire
Parieurs intermédiaires ou avancés qui veulent structurer leur réflexion et mieux suivre leur performance.

---

## 10. Parcours utilisateur principal

### 10.1 Onboarding
L’utilisateur répond à quelques questions pour établir son profil initial.

Exemples d’informations collectées :
- marchés préférés,
- préférence simple/combiné,
- niveau de risque,
- plage de cote cible,
- nombre moyen de picks souhaités,
- niveau d’expérience.

Les équipes ou championnats suivis pourront être intégrés plus tard, notamment lors de l’ouverture à d’autres compétitions.

### 10.2 Consultation des matchs
L’utilisateur consulte les matchs de Ligue 1 à venir et accède aux marchés disponibles.

### 10.3 Consultation des picks
Pour chaque match, le produit peut afficher des picks recommandés, accompagnés d’éléments de contexte et d’explication.

### 10.4 Construction d’un combiné
L’utilisateur compose un combiné à partir de picks proposés ou choisis, puis ajuste sa sélection.

### 10.5 Validation d’un ticket
Une fois validé, le ticket devient un objet suivi dans l’application.

### 10.6 Historique et feedback
L’utilisateur retrouve ses tickets passés, suit ses résultats et accède à des enseignements utiles sur ses habitudes.

---

## 11. Fonctionnalités prioritaires

### 11.1 Priorité 1
- création de compte,
- onboarding de préférences,
- liste des matchs Ligue 1,
- consultation des marchés et des cotes,
- suggestions de picks,
- création de combiné,
- ajout et suppression de picks,
- calcul de la cote finale,
- validation d’un ticket,
- suivi de ticket,
- historique,
- profil utilisateur,
- personnalisation initiale.

### 11.2 Priorité 2
- explications des picks,
- filtres avancés sur les marchés,
- niveau de confiance ou de pertinence,
- modes de combinés selon le risque,
- recommandations post-ticket,
- dashboard de performance personnelle,
- notifications liées aux tickets et aux matchs.

---

## 12. Modules fonctionnels

### 12.1 Onboarding
Objectif : établir un profil utilisateur initial exploitable immédiatement.

### 12.2 Matchs et marchés
Objectif : présenter les matchs de Ligue 1 et les marchés disponibles avec leurs cotes.

### 12.3 Recommandation de picks
Objectif : proposer des picks adaptés au profil utilisateur et au contexte du match.

### 12.4 Contexte et explicabilité
Objectif : donner du sens aux recommandations avec des justifications lisibles.

### 12.5 Combiné
Objectif : permettre à l’utilisateur de composer et ajuster sa sélection.

### 12.6 Ticket et suivi
Objectif : suivre dans le temps la sélection validée par l’utilisateur.

### 12.7 Historique et feedback
Objectif : restituer les performances passées et améliorer la personnalisation future.

---

## 13. Données métier principales

### 13.1 Utilisateur
- profil,
- préférences déclarées,
- préférences observées,
- historique des tickets.

### 13.2 Match
- championnat,
- équipes,
- date,
- statut,
- score,
- marchés.

### 13.3 Pick
- match,
- marché,
- sélection,
- cote,
- justification,
- statut.

### 13.4 Combiné
- liste de picks,
- cote totale,
- profil de risque,
- date de création.

### 13.5 Ticket
- sélection finale validée,
- statut,
- résultat.

---

## 14. Règles métier clés

- Un pick doit toujours être lié à un match et à un marché.
- Un pick recommandé doit être explicable.
- Le combiné doit recalculer sa cote à chaque modification.
- L’utilisateur conserve le contrôle final sur la sélection.
- Le ticket n’est pas un pari placé.
- Le ticket validé alimente l’historique utilisateur.
- Les préférences déclarées et observées doivent être distinguées.

---

## 15. Critères de succès produit

- l’utilisateur comprend la proposition de valeur,
- le temps d’analyse perçu diminue,
- les picks recommandés sont jugés pertinents,
- les utilisateurs utilisent réellement le combiné,
- le suivi historique apporte une valeur perçue,
- la personnalisation s’améliore avec l’usage.

---

## 16. Synthèse

Le produit à construire est un assistant de picks sportifs personnalisé, centré sur la Ligue 1, pensé pour réduire l’analyse manuelle, contextualiser les recommandations et apprendre progressivement des comportements utilisateur.

Le PRD définit ici le produit, son périmètre, ses fonctionnalités prioritaires et ses règles métier. Les choix techniques, les dépendances de données, l’architecture et les décisions d’implémentation devront être documentés séparément.

