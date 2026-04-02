# ADR — Registre des décisions d’architecture et de cadrage

## 1. Objet du document

Ce document consigne les décisions structurantes validées ensemble.

Une décision ne doit apparaître ici que lorsqu’elle a été explicitement discutée et actée. Les options encore ouvertes doivent rester hors de ce registre ou être marquées comme non décidées.

Le registre couvre les décisions produit, data, architecture, delivery ou gouvernance documentaire lorsqu’elles ont un impact structurant.

---

## 2. Statuts autorisés

- Proposé
- En discussion
- Validé
- Supersédé
- Abandonné

---

## 3. Format d’une décision

Chaque décision doit suivre la structure suivante :

### ADR-XXX — Titre
- Statut :
- Date :
- Contexte :
- Options considérées :
- Décision :
- Conséquences :
- Documents liés :

---

## 4. Registre initial

### ADR-001 — Nature du produit
- Statut : Validé
- Date : 2026-04-01
- Contexte : Il fallait clarifier la nature du produit afin d’éviter toute ambiguïté sur son positionnement.
- Options considérées :
  - application de conseil et d’aide à la décision,
  - application de prise de pari intégrée.
- Décision : Le produit est une application de conseil et d’aide à la décision. Il ne permet pas de placer un pari.
- Conséquences :
  - le ticket est un objet de suivi, pas un pari exécuté,
  - le produit reste centré sur l’analyse, la personnalisation, le combiné et l’historique,
  - les questions d’intégration bookmaker sortent du périmètre initial.
- Documents liés : PRP, PRD

### ADR-002 — Périmètre de lancement
- Statut : Validé
- Date : 2026-04-01
- Contexte : Il fallait cadrer le MVP pour éviter la dispersion fonctionnelle.
- Options considérées :
  - lancement multi-championnats,
  - lancement centré sur un seul championnat.
- Décision : Le produit démarre sur la Ligue 1 uniquement.
- Conséquences :
  - le périmètre initial est mieux maîtrisé,
  - les besoins de données et de modélisation restent contenus,
  - l’extension à d’autres championnats sera traitée ultérieurement.
- Documents liés : PRP, PRD

### ADR-003 — Priorités fonctionnelles initiales
- Statut : Validé
- Date : 2026-04-01
- Contexte : Il fallait déterminer le niveau d’ambition fonctionnelle du MVP.
- Options considérées :
  - couvrir l’ensemble des idées dès le départ,
  - concentrer le build sur les priorités 1 et 2.
- Décision : Le build doit se concentrer sur les priorités 1 et 2.
- Conséquences :
  - le produit initial reste discipliné,
  - les fonctionnalités différées ne doivent pas polluer le MVP,
  - le backlog devra refléter cet arbitrage.
- Documents liés : PRD

### ADR-004 — Périmètre de l’IA
- Statut : Validé
- Date : 2026-04-01
- Contexte : L’IA est centrale dans le produit mais son rôle devait être délimité clairement.
- Options considérées :
  - IA comme moteur de prédiction opaque,
  - IA comme assistant de personnalisation, d’explication et de feedback.
- Décision : L’IA est utilisée pour personnaliser, prioriser, expliquer, recommander et apprendre de l’historique. Elle ne doit ni promettre des résultats ni agir comme un moteur de pari automatique.
- Conséquences :
  - l’explicabilité devient une exigence structurante,
  - les fonctionnalités IA doivent rester lisibles et crédibles,
  - la communication produit doit éviter toute surpromesse.
- Documents liés : PRP, PRD

### ADR-005 — Doctrine documentaire
- Statut : Validé
- Date : 2026-04-01
- Contexte : Il fallait clarifier la manière de documenter le projet sans mélanger les sujets.
- Options considérées :
  - documents larges mélangeant produit, technique et décisions,
  - corpus structuré avec un rôle clair par document.
- Décision : Chaque document conserve un rôle strict. Le PRP porte la direction, le PRD porte le produit, et les arbitrages structurants sont consignés dans un ADR dédié.
- Conséquences :
  - les sujets techniques seront documentés séparément quand ils seront discutés et validés,
  - les décisions ne doivent pas être implicites,
  - la documentation devient une source de vérité plus fiable.
- Documents liés : PRP, PRD, ADR

### ADR-006 — Stratégie mobile
- Statut : Validé
- Date : 2026-04-01
- Contexte : Le produit doit être disponible sur iOS et Android avec une forte exigence UX/UI dès le départ. Il fallait choisir une orientation mobile cohérente avec cette ambition, tout en restant compatible avec une approche disciplinée et pragmatique.
- Options considérées :
  - Flutter,
  - React Native,
  - développement natif iOS + Android.
- Décision : Flutter est retenu comme technologie mobile cible.
- Conséquences :
  - une base mobile cross-platform devient l’hypothèse de travail officielle,
  - les futurs documents techniques devront se construire autour de Flutter,
  - le niveau d’exigence UX/UI devra être pris en compte très tôt dans la structuration du design system et des maquettes,
  - ce choix ne préjuge pas encore des autres choix techniques non discutés.
- Documents liés : ADR

### ADR-007 — Outil de ticketing
- Statut : Validé
- Date : 2026-04-01
- Contexte : Le projet nécessite un outil de ticketing consultable et modifiable par l’agent orchestrateur. L’outil ne doit pas être isolé du reste du système de delivery.
- Options considérées :
  - YouTrack intégré à l’orchestration,
  - autre solution de ticketing.
- Décision : YouTrack est retenu comme outil de ticketing du projet.
- Conséquences :
  - YouTrack devient un composant actif du modèle opératoire,
  - l’orchestrateur devra pouvoir lire et modifier les tickets,
  - les workflows, champs et transitions devront être pensés pour un usage à la fois humain et agentique,
  - un document d’exigences dédié précisera les attentes fonctionnelles et de gouvernance autour de cet outillage.
- Documents liés : Operating Model, SDLC, Ticketing Tool Requirements

---

## 5. Décisions ouvertes

Les sujets suivants ne sont pas encore décidés et ne doivent pas être considérés comme actés :
- stack backend,
- architecture technique cible,
- stratégie data et choix des fournisseurs,
- composition exacte de l’équipe,
- structure documentaire détaillée au-delà du socle minimal.

