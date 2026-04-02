# UX/UI Foundations

## 1. Objet du document

Ce document définit les fondations UX/UI du produit.

Il fixe le niveau d’ambition, les principes d’expérience, les piliers de design, les règles de cohérence, les attentes sur les interactions et la méthode de conception à suivre avant le développement.

Il ne contient pas encore les maquettes détaillées écran par écran. Il constitue le socle qui doit guider leur création.

---

## 2. Intention

L’application doit être perçue comme un produit :
- crédible,
- premium,
- engageant,
- moderne,
- lisible,
- cohérent,
- rassurant.

L’objectif n’est pas de créer une interface tape-à-l’œil. L’objectif est de construire une expérience forte, fluide et distinctive, qui donne envie à l’utilisateur de revenir chaque jour.

L’UX/UI doit soutenir à la fois :
- la compréhension,
- la confiance,
- la rétention,
- la rapidité d’usage,
- la perception de qualité du produit.

---

## 3. Positionnement d’expérience

Le produit doit se situer à l’intersection de trois attentes :
- la richesse informationnelle d’un outil d’analyse,
- la simplicité perçue d’une application grand public bien pensée,
- la qualité visuelle d’un produit digital premium.

L’expérience ne doit donc être ni austère, ni confuse, ni surchargée.

---

## 4. Principes UX directeurs

### 4.1 Compréhension immédiate
L’utilisateur doit comprendre rapidement :
- où il se trouve,
- ce qu’il peut faire,
- pourquoi une information est importante,
- quelle est la prochaine action utile.

### 4.2 Hiérarchie forte de l’information
Les écrans doivent rendre visible la priorité entre :
- information clé,
- contexte utile,
- détail secondaire,
- action disponible.

### 4.3 Réduction de la charge cognitive
Le produit doit simplifier l’analyse, pas reproduire le chaos informationnel des usages actuels du pari sportif.

### 4.4 Cohérence des comportements
Un composant, une action ou un motif visuel ne doit pas changer arbitrairement de sens d’un écran à l’autre.

### 4.5 Contrôle utilisateur
L’utilisateur doit sentir qu’il garde la maîtrise de ses picks, de ses combinés et de ses préférences.

### 4.6 Explicabilité intégrée
Les explications, le contexte et les justifications ne doivent pas être traités comme des annexes. Ils font partie de l’expérience principale.

### 4.7 Densité maîtrisée
Le produit doit pouvoir présenter des informations riches sans devenir écrasant. Cela implique un vrai travail sur les niveaux de lecture, les regroupements et les révélations progressives.

---

## 5. Piliers UI

### 5.1 Premium sobre
L’interface doit être travaillée, moderne et désirable, sans effets excessifs ni surcharge décorative.

### 5.2 Lisibilité d’abord
La lisibilité passe avant l’ornement. Le produit doit être agréable à consulter sur mobile, y compris dans des contextes d’attention fragmentée.

### 5.3 Cohérence systémique
Les mêmes principes de composition, d’espacement, de hiérarchie, de feedback et de mouvement doivent se retrouver partout.

### 5.4 Identité visuelle distinctive
Le produit doit disposer d’une personnalité visuelle propre, suffisamment marquée pour être mémorable, sans nuire à la clarté.

### 5.5 Mouvement subtil
Les animations et transitions doivent renforcer la compréhension et la qualité perçue, jamais distraire l’utilisateur.

---

## 6. Émotions et perception recherchées

L’expérience doit idéalement produire chez l’utilisateur les sensations suivantes :
- confiance,
- maîtrise,
- clarté,
- fluidité,
- modernité,
- satisfaction d’usage,
- envie de revenir.

L’interface ne doit pas évoquer :
- l’agressivité publicitaire,
- l’excitation artificielle,
- le casino tapageur,
- la confusion,
- la promesse implicite de gain facile.

---

## 7. Rôle de l’UX/UI dans la crédibilité produit

L’UX/UI est un levier direct de crédibilité.

La confiance de l’utilisateur dépend aussi de :
- la manière dont les informations sont hiérarchisées,
- la façon dont les explications sont restituées,
- la stabilité visuelle des écrans,
- la qualité des feedbacks,
- la sensation de maîtrise donnée à l’utilisateur.

Une interface confuse ou trop sensationnaliste affaiblirait le positionnement du produit.

---

## 8. Principes d’interaction

### 8.1 Chaque interaction doit avoir un rôle
Une interaction ne doit exister que si elle apporte de la compréhension, de la fluidité ou de la valeur perçue.

### 8.2 Les micro-interactions doivent être discrètes
Les retours visuels, animations, surbrillances ou transitions doivent rester élégants et mesurés.

### 8.3 Les états doivent être explicites
Les composants doivent clairement refléter leurs états :
- actif,
- inactif,
- sélectionné,
- en attente,
- verrouillé,
- validé,
- erreur.

### 8.4 Les gestes et actions doivent rester intuitifs
Le produit doit éviter les interactions “originales” mais peu compréhensibles. La singularité doit venir de la qualité d’exécution, pas de conventions cassées inutilement.

---

## 9. Exigence mobile-first

L’expérience doit être pensée en priorité pour un usage mobile natif.

Cela implique :
- confort de lecture sur petits écrans,
- zones d’interaction adaptées au pouce,
- gestion claire des listes, filtres et cartes,
- priorité donnée à la rapidité de scan,
- gestion propre des états de chargement et d’actualisation.

---

## 10. Règles de conception de l’information

Les écrans devront toujours clarifier :
- l’objectif de l’écran,
- l’information principale,
- le contexte utile,
- les actions disponibles,
- le niveau de priorité de chaque bloc.

La logique de révélation progressive est recommandée :
- montrer l’essentiel immédiatement,
- laisser l’utilisateur approfondir les détails si besoin,
- éviter les murs d’information.

---

## 11. Grandes familles d’écrans à concevoir

Le produit devra au minimum couvrir les familles d’écrans suivantes :
- onboarding,
- authentification,
- home,
- liste des matchs,
- détail match,
- consultation des picks,
- combiné,
- ticket et suivi,
- historique,
- insights / performance,
- profil / préférences,
- notifications / états système si nécessaire.

Ces familles devront être détaillées ensuite dans des documents de flows et de screen specs.

---

## 12. Design system — attentes minimales

Avant le développement, le projet devra disposer d’un socle de design system couvrant au minimum :
- couleurs,
- typographie,
- espacements,
- grille,
- icônes,
- élévation / surfaces,
- composants de base,
- composants métier,
- états des composants,
- règles de composition.

Le design system devra être suffisamment structuré pour soutenir la cohérence, sans devenir un chantier disproportionné au départ.

---

## 13. Composants métier clés à anticiper

Le produit devra probablement disposer de composants métier dédiés, par exemple :
- carte match,
- carte pick,
- bloc de justification,
- bloc de contexte,
- carte combiné,
- résumé de ticket,
- indicateur de confiance / pertinence,
- filtre de marché,
- sélecteur de niveau de risque,
- blocs d’insights utilisateur.

Ces composants devront être pensés tôt pour éviter une UX fragmentée.

---

## 14. États UX à ne pas oublier

Chaque écran clé devra être pensé avec ses états :
- vide,
- chargement,
- succès,
- erreur,
- indisponibilité de données,
- mise à jour en cours,
- absence de recommandation,
- absence d’historique.

Le produit ne doit pas être conçu uniquement pour le cas nominal.

---

## 15. Méthode de conception recommandée avant build

Avant de lancer le développement d’un écran ou d’un flux, les étapes suivantes sont recommandées :
1. clarification de l’objectif de l’écran,
2. définition du parcours concerné,
3. priorisation des informations à afficher,
4. identification des composants nécessaires,
5. définition des états et interactions,
6. maquettage,
7. validation,
8. seulement ensuite passage en spécification de build.

Le développement ne doit pas être utilisé comme substitut à la conception UX/UI.

---

## 16. Livrables UX/UI attendus

Le chantier design devra produire au minimum :
- un document de fondations UX/UI,
- une architecture d’information,
- les user flows,
- les principes de navigation,
- les fondations du design system,
- les composants principaux,
- les maquettes de tous les écrans clés,
- les états et variantes,
- une documentation d’usage suffisante pour le build.

---

## 17. Rôles impliqués

Le chantier UX/UI mobilise au minimum :
- l’Agent UX Strategist,
- l’Agent UI Designer / Design System,
- l’Agent UX Writing,
- l’Agent Product Manager,
- le sponsor humain pour validation.

Les leads techniques doivent être consultés suffisamment tôt pour limiter les écarts entre intention et faisabilité.

---

## 18. Risques à éviter

- design traité trop tard,
- écrans pensés isolément sans système,
- surdesign au détriment de la lisibilité,
- sous-design conduisant à une expérience banale,
- interactions gadget,
- absence de travail sur les états,
- manque de cohérence entre produit, design et build.

---

## 19. Critères de réussite

Le chantier UX/UI sera considéré comme bien engagé si :
- le produit dégage une identité claire,
- les parcours principaux sont intuitifs,
- l’information est hiérarchisée sans surcharge,
- les composants sont cohérents,
- les maquettes permettent un handoff propre vers le build,
- la qualité perçue est élevée dès les premiers écrans.

---

## 20. Conclusion

L’UX/UI n’est pas un habillage du produit. C’est un pilier stratégique du projet.

Ce document fixe le cadre dans lequel les maquettes, composants, flows et choix d’interface devront être construits. Il sert de référence avant toute phase de design détaillé puis de développement.

