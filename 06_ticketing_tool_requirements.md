# Ticketing Tool Requirements — YouTrack intégré à l’orchestration

## 1. Objet du document

Ce document définit les exigences attendues de l’outil de ticketing du projet.

Il formalise la manière dont YouTrack doit être utilisé pour soutenir à la fois :
- le pilotage humain,
- l’orchestration par agents,
- la traçabilité du delivery,
- la gouvernance des changements.

Il ne remplace ni le SDLC ni le modèle opératoire. Il précise les attentes vis-à-vis de l’outil de ticketing retenu.

---

## 2. Décision de référence

Le projet retient YouTrack comme outil de ticketing.

Cette décision n’a de valeur que dans le cadre suivant : YouTrack doit être traité comme un composant intégré de l’orchestration et non comme un silo isolé.

---

## 3. Principes directeurs

### 3.1 Le ticketing est un système vivant
L’outil ne sert pas uniquement à stocker des tickets. Il doit refléter l’état réel du travail.

### 3.2 L’orchestrateur doit pouvoir agir
L’agent orchestrateur doit pouvoir consulter et mettre à jour les tickets selon les droits et règles définis.

### 3.3 L’humain garde la maîtrise
Les automatisations et actions agentiques ne doivent pas supprimer les validations humaines nécessaires.

### 3.4 Le workflow doit rester lisible
Le paramétrage de l’outil doit soutenir le processus, sans le rendre opaque ou inutilement complexe.

---

## 4. Exigences fonctionnelles

YouTrack doit permettre :
- la création de tickets,
- la consultation des tickets,
- la modification des tickets,
- l’ajout de commentaires,
- la mise à jour des statuts,
- l’affectation ou réaffectation,
- l’utilisation de champs structurants,
- le filtrage par type, statut, lot, priorité ou responsabilité,
- l’exploitation du backlog,
- l’utilisation d’un board adapté au suivi du flux.

---

## 5. Exigences pour l’orchestration par agents

L’outil doit pouvoir être utilisé par l’agent orchestrateur pour :
- lire l’état courant du backlog,
- identifier les tickets bloqués,
- vérifier les handoffs,
- créer ou enrichir des tickets,
- faire évoluer certains statuts,
- ajouter des commentaires de coordination,
- signaler les dépendances,
- soutenir la préparation des lots.

Les actions automatiques doivent rester alignées avec les règles de gouvernance du projet.

---

## 6. Exigences de workflow

Le workflow de tickets doit :
- supporter les statuts définis par le SDLC,
- éviter les transitions ambiguës,
- permettre l’identification des tickets bloqués,
- distinguer validation fonctionnelle et release,
- soutenir la séparation build / run,
- permettre l’application de règles de passage ou de contrôles si nécessaire.

---

## 7. Exigences de gouvernance

YouTrack doit permettre de soutenir les pratiques suivantes :
- traçabilité des changements de statut,
- visibilité sur l’historique du ticket,
- clarté sur le propriétaire courant,
- documentation des commentaires et décisions,
- distinction entre les tickets en discussion, en développement, en recette et livrés.

---

## 8. Exigences de sécurité et d’accès

L’utilisation agentique de YouTrack doit respecter les principes suivants :
- comptes et accès clairement gouvernés,
- permissions adaptées au rôle,
- actions traçables,
- usage contrôlé des accès programmatiques,
- limitation des droits au strict nécessaire.

---

## 9. Exigences de qualité documentaire

Un ticket prêt à être traité doit contenir, selon son type :
- un objectif clair,
- un périmètre compréhensible,
- des critères d’acceptation,
- des dépendances connues,
- les éléments utiles au handoff suivant.

YouTrack ne doit pas être utilisé comme simple liste de sujets vagues.

---

## 10. Exigences de pilotage

Le ticketing doit permettre de piloter au minimum :
- le flux d’avancement,
- les tickets bloqués,
- la répartition build / run,
- l’état des lots,
- les tickets prêts pour QA,
- les tickets prêts pour release.

---

## 11. Exigences d’intégration

YouTrack doit être considéré comme intégrable dans l’écosystème du projet.

Cela implique que son usage devra permettre, directement ou via intégration :
- lecture automatisée,
- écriture contrôlée,
- exploitation par l’orchestrateur,
- cohérence avec les workflows du projet.

Les détails techniques de cette intégration seront traités dans les documents techniques appropriés.

---

## 12. Risques à éviter

- YouTrack utilisé uniquement comme tableau manuel,
- workflows trop compliqués,
- tickets sans qualité minimale,
- automatisations opaques,
- absence de contrôle sur les actions agents,
- confusion entre statut réel et statut affiché.

---

## 13. Conclusion

YouTrack est retenu comme outil de ticketing du projet car il doit pouvoir devenir un composant actif du système de delivery.

La valeur de cet outil dépendra moins de son adoption nominale que de sa bonne intégration à l’orchestration, à la gouvernance et à la discipline documentaire du projet.

