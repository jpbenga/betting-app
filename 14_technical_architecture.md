# Technical Architecture

## 1. Objet du document

Ce document décrit l’architecture technique cible du projet à un niveau structurant.

Il a pour rôle de fixer les principes techniques validés, les grands blocs du système, les responsabilités de chaque couche et les règles de conception à respecter avant le lancement du build.

Il ne constitue pas encore un document d’implémentation détaillé ni un dossier d’infrastructure complet. Il sert de cadre de référence technique.

---

## 2. Principes validés

Les principes suivants sont considérés comme validés à ce stade :
- application mobile Flutter,
- architecture mobile modulaire orientée features,
- backend modulaire central,
- moteur de recommandation explicable fondé sur règles et scoring au départ,
- approche stable et disciplinée sur les versions et dépendances,
- documentation et traçabilité comme piliers de pilotage.

---

## 3. Principes directeurs d’architecture

### 3.1 Simplicité structurée
L’architecture doit être suffisamment structurée pour être scalable, sans introduire une complexité prématurée.

### 3.2 Modularité claire
Le produit doit être organisé en modules métier et techniques cohérents, avec des responsabilités explicites.

### 3.3 Explicabilité et traçabilité
Les composants liés aux recommandations, aux données et aux tickets doivent rester auditables.

### 3.4 Compatibilité avec le delivery assisté par IA
L’architecture doit être lisible, découpable et documentable pour permettre à une équipe d’agents de travailler proprement sans dérive.

### 3.5 Réduction des risques de compatibilité
Les choix techniques doivent privilégier la stabilité, la reproductibilité et la maîtrise des versions.

---

## 4. Vue d’ensemble du système

Le système cible s’articule autour des blocs suivants :
- application mobile Flutter,
- backend API central,
- services logiques métier à l’intérieur du backend,
- couche d’ingestion et de normalisation des données,
- moteur de recommandation explicable,
- stockage transactionnel,
- couche analytique ou agrégats dédiés,
- YouTrack comme outil de pilotage intégré,
- documentation comme source de vérité.

---

## 5. Architecture mobile

## 5.1 Rôle de l’application mobile
L’application mobile est le point d’entrée principal de l’expérience utilisateur.

Elle doit couvrir :
- authentification,
- onboarding,
- consultation des matchs,
- consultation des picks,
- construction du combiné,
- suivi des tickets,
- historique,
- insights,
- profil et préférences.

## 5.2 Organisation recommandée
L’application mobile doit suivre une architecture modulaire orientée features.

### Structure de haut niveau recommandée
- `core/`
- `design_system/`
- `shared/`
- `features/auth/`
- `features/onboarding/`
- `features/home/`
- `features/matches/`
- `features/picks/`
- `features/combo/`
- `features/tickets/`
- `features/history/`
- `features/insights/`
- `features/profile/`

## 5.3 Structure interne par feature
Chaque feature devra idéalement distinguer :
- présentation,
- logique applicative ou contrôleurs,
- domaine,
- accès aux données.

## 5.4 Objectif de cette structure
Cette organisation doit permettre :
- une meilleure lisibilité,
- une meilleure séparation des responsabilités,
- une meilleure capacité de maintenance,
- une meilleure compatibilité avec une production assistée par agents.

---

## 6. Backend central modulaire

## 6.1 Choix d’architecture
Le backend initial est conçu comme un backend central modulaire.

Le projet ne part pas, à ce stade, sur une architecture microservices.

## 6.2 Raisons du choix
- limitation de la complexité initiale,
- réduction des coûts de coordination,
- plus grande lisibilité,
- meilleure vitesse d’exécution pour un MVP,
- meilleure compatibilité avec une approche Lean.

## 6.3 Modules logiques recommandés
Le backend devra au minimum distinguer les domaines suivants :
- auth / user,
- profile / preferences,
- matches / competitions,
- markets / odds,
- recommendations,
- combo / ticket,
- history / insights,
- notifications,
- admin / config,
- integrations / data ingestion.

## 6.4 Exigence de découpage
Même dans une codebase centrale, les frontières métier doivent être explicites.

---

## 7. Couche de données et intégrations

## 7.1 Principe général
Le système ne doit pas être directement couplé aux formats des fournisseurs externes.

## 7.2 Couches recommandées
Trois couches doivent être distinguées :
- ingestion,
- normalisation,
- exposition métier.

### Ingestion
Récupération des données externes :
- matchs,
- marchés,
- cotes,
- données contextuelles.

### Normalisation
Transformation des données externes dans un modèle interne stable.

### Exposition métier
Mise à disposition des données utiles au mobile, au moteur de recommandation, aux tickets et aux insights.

## 7.3 Bénéfices
- réduction du couplage fournisseur,
- amélioration de la robustesse,
- facilité de remplacement partiel d’une source,
- homogénéité de traitement.

---

## 8. Moteur de recommandation

## 8.1 Orientation retenue
Le moteur de recommandation initial doit être explicable.

## 8.2 Approche recommandée
Le moteur doit s’appuyer sur :
- règles métier,
- signaux utilisateur,
- préférences déclarées,
- comportements observés,
- scoring simple,
- logique de priorisation lisible.

## 8.3 Ce qui est exclu au départ
- modèle opaque difficilement explicable,
- IA présentée comme prédiction magique,
- logique impossible à auditer.

## 8.4 Finalité
Le moteur doit produire des recommandations :
- crédibles,
- personnalisées,
- traçables,
- compréhensibles.

---

## 9. Stockage et états

## 9.1 Besoins principaux
Le système devra gérer au minimum :
- comptes utilisateur,
- préférences,
- historique comportemental,
- matchs,
- marchés,
- cotes,
- picks générés,
- combinés,
- tickets,
- historique,
- insights,
- événements analytiques.

## 9.2 Séparation recommandée
Une distinction devra être maintenue entre :
- données transactionnelles vivantes,
- agrégats ou données analytiques,
- événements d’usage.

## 9.3 Exigence de cohérence
Les objets métier importants doivent être historisables, en particulier :
- recommandations,
- tickets,
- changements de préférences,
- événements utilisateurs significatifs.

---

## 10. Architecture d’orchestration agentique

## 10.1 Rôle de l’orchestration
L’orchestration ne fait pas partie du produit utilisateur final, mais du système de delivery.

## 10.2 Composants de cette orchestration
- documentation projet,
- YouTrack,
- équipe d’agents spécialisée,
- validations humaines.

## 10.3 Principe
Le système doit rester piloté et traçable.

Les agents ne doivent pas agir dans une logique opaque ou sans cadre documentaire.

---

## 11. Principes de sécurité, qualité et exploitation

## 11.1 Sécurité
Les accès, secrets, environnements et permissions devront être gérés avec discipline.

## 11.2 Qualité
Les modules devront rester testables, documentés et suffisamment isolés pour limiter les régressions.

## 11.3 Exploitation
L’architecture devra permettre :
- observation des erreurs,
- suivi des flux critiques,
- suivi des données,
- pilotage des releases.

---

## 12. Contraintes de versions et dépendances

## 12.1 Principe central
L’architecture doit être compatible avec une gouvernance stricte des versions.

## 12.2 Conséquences
Cela implique :
- choix techniques compatibles avec le stable channel Flutter,
- dépendances introduites avec version explicitement définie,
- lockfiles commités,
- maîtrise du périmètre de dépendances,
- documentation systématique des choix structurants.

## 12.3 Document lié
La politique détaillée de gouvernance des versions est décrite dans un document dédié.

---

## 13. Ce que cette architecture ne décide pas encore

Ce document ne fixe pas encore :
- le langage backend final,
- la base de données finale,
- le détail de l’infrastructure cloud,
- le détail des fournisseurs de données,
- le détail du CI/CD,
- le détail du monitoring.

Ces sujets seront traités dans des documents complémentaires.

---

## 14. Bénéfices attendus

Cette architecture doit permettre :
- un démarrage discipliné,
- une bonne lisibilité pour les agents et humains,
- une évolution progressive sans refonte immédiate,
- un bon équilibre entre rapidité et robustesse,
- une meilleure maîtrise des compatibilités et dépendances.

---

## 15. Conclusion

L’architecture technique retenue à ce stade repose sur un principe simple : construire un système mobile-first, modulaire, traçable et explicable, sans sur-ingénierie.

Elle est cohérente avec la vision produit, le cadre Lean/ITIL 4, l’usage de Flutter et l’ambition de pilotage assisté par agents.

Ce document fixe la structure de référence avant les décisions techniques plus détaillées à venir.

