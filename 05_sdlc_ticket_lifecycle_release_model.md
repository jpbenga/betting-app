# SDLC, Ticket Lifecycle & Release Model

## 1. Objet du document

Ce document décrit le cadre de delivery du projet.

Il définit :
- le cycle de vie d’un ticket,
- les états de travail,
- les handoffs,
- la distinction entre branches et environnements,
- la logique de release,
- la séparation entre build et run.

Il sert de référence de fonctionnement pour l’exécution du projet.

---

## 2. Principes directeurs

### 2.1 Un ticket doit être traçable de bout en bout
Chaque ticket doit avoir :
- un objectif clair,
- un statut explicite,
- un propriétaire au moment où il est traité,
- des critères d’acceptation,
- une sortie identifiable.

### 2.2 Les états doivent refléter la réalité
Un ticket ne doit pas être “validé” s’il n’a pas été effectivement recetté. Un ticket ne doit pas être “released” s’il n’est pas livré dans l’environnement visé.

### 2.3 Le processus doit rester lisible
Le workflow doit être assez structuré pour sécuriser la delivery, mais pas au point de devenir bureaucratique.

### 2.4 La qualité intervient avant la release, pas après
La recette, les revues et la vérification doivent être intégrées au flux principal.

---

## 3. Typologie des tickets

Le backlog pourra distinguer plusieurs catégories de tickets :
- Epic,
- Feature,
- Story,
- Task,
- Bug,
- Tech Task,
- Design Task,
- QA Task.

La granularité exacte pourra être ajustée plus tard, mais le principe de distinction entre fonctionnalité, tâche technique et correction doit être conservé.

---

## 4. Workflow recommandé des tickets

## 4.1 Statuts principaux

### Open
Le besoin existe mais n’est pas encore analysé.

### In Analysis
Le ticket est en cours de cadrage produit, fonctionnel ou design.

### Ready for Dev
Le ticket est suffisamment défini pour passer en implémentation.

### In Progress
Le ticket est en cours de réalisation.

### Code Review 1
Une première revue est demandée.

### Code Review 2
Une seconde revue ou validation technique complémentaire est demandée.

### Ready for QA
Le ticket est implémenté et prêt à être recetté.

### In QA
Le ticket est en cours de recette, de validation fonctionnelle ou de vérification de non-régression.

### Validated
Le ticket est validé fonctionnellement.

### Ready for Release
Le ticket est validé et intégré dans un lot prêt à être livré.

### Released
Le ticket a été livré dans l’environnement cible prévu pour la release.

### Done
Le ticket est clôturé.

## 4.2 Statuts transverses

### Blocked
Le ticket ne peut pas progresser tant qu’un blocage n’est pas levé.

### Rejected
Le ticket n’est pas retenu dans sa forme actuelle.

### Deferred
Le ticket est volontairement repoussé.

---

## 5. Conditions de passage recommandées

### Open → In Analysis
Le besoin a été pris en charge.

### In Analysis → Ready for Dev
Le ticket dispose au minimum de :
- son objectif,
- son périmètre,
- ses critères d’acceptation,
- les dépendances connues,
- les éléments de design ou de spécification nécessaires.

### Ready for Dev → In Progress
Le ticket est pris par un agent de build.

### In Progress → Code Review 1
Le travail est terminé par son auteur et prêt à être relu.

### Code Review 1 → Code Review 2
Une seconde validation est jugée nécessaire selon le niveau de criticité.

### Code Review 1 ou 2 → Ready for QA
Le ticket est jugé techniquement acceptable.

### Ready for QA → In QA
La recette démarre.

### In QA → Validated
Les critères d’acceptation sont satisfaits.

### Validated → Ready for Release
Le ticket est intégré dans un lot de release.

### Ready for Release → Released
Le lot a été déployé sur l’environnement concerné.

### Released → Done
Le ticket est clôturé administrativement ou après une vérification finale post-release si nécessaire.

---

## 6. Handoffs

Les transitions entre états doivent correspondre à des handoffs explicites :
- PM / BA vers design,
- design vers build,
- build vers review,
- review vers QA,
- QA vers validation,
- validation vers release.

Chaque handoff doit idéalement s’accompagner d’un commentaire, d’une checklist ou d’un livrable associé.

---

## 7. Build et run

## 7.1 Build
Le build couvre la création de nouvelles fonctionnalités, évolutions et améliorations planifiées.

## 7.2 Run
Le run couvre :
- corrections de bugs,
- stabilisation,
- incidents,
- ajustements de production,
- petites améliorations correctives.

Cette distinction est importante pour la priorisation, la charge et la préparation des releases.

---

## 8. Branches et environnements

## 8.1 Distinction
Une branche est un mécanisme de gestion du code source.
Un environnement est un lieu d’exécution ou de validation de l’application.

Ces deux notions ne doivent pas être confondues.

## 8.2 Modèle de branches recommandé

### feature/*
Branche de développement d’un sujet précis.

### develop
Branche d’intégration des travaux en cours.

### release/*
Branche préparant une version à livrer.

### hotfix/*
Branche dédiée à une correction urgente.

### main
Branche de référence de production.

Ce modèle est une base de travail et pourra être affiné plus tard.

## 8.3 Modèle d’environnements recommandé

### local
Environnement individuel de travail.

### dev
Environnement d’intégration technique.

### staging
Environnement de validation proche de la production.

### prod
Environnement de production.

Un environnement supplémentaire de type demo ne doit être ajouté que si un besoin clair le justifie.

---

## 9. Modèle de release

## 9.1 Principe
La release doit être préparée comme un lot cohérent de tickets validés.

## 9.2 Étapes recommandées
- sélection des tickets validés,
- préparation du lot,
- vérifications finales,
- déploiement sur l’environnement cible,
- vérification post-déploiement,
- clôture documentaire.

## 9.3 Candidate release
Une release candidate peut être préparée sur une branche dédiée ou un lot clairement identifié lorsque le volume ou la criticité le justifie.

---

## 10. Critères minimaux de qualité avant release

Un ticket ne doit pas être proposé à la release sans :
- critères d’acceptation satisfaits,
- revue technique effectuée,
- recette menée,
- impacts connus,
- documentation ou commentaires utiles mis à jour si nécessaire.

---

## 11. YouTrack et outillage

Le workflow de ticket pourra être implémenté dans YouTrack avec :
- des statuts explicites,
- des transitions contrôlées,
- des champs obligatoires selon le type de ticket,
- des automatisations simples si elles apportent de la valeur.

L’outillage doit servir le processus, pas le complexifier artificiellement.

---

## 12. Liens avec QA, sécurité et analytics

Le cycle de vie d’un ticket ne doit pas oublier :
- les impacts sur les tests,
- les impacts sur la sécurité,
- les impacts sur l’observabilité,
- les impacts sur l’analytics et la mesure produit.

Ces vérifications doivent être intégrées dans les critères de sortie quand elles sont pertinentes.

---

## 13. Risques à éviter

- workflow trop lourd,
- validation ambiguë,
- tickets insuffisamment cadrés,
- confusion entre validation et release,
- confusion entre branches et environnements,
- absence de distinction build/run,
- absence de critères d’acceptation testables.

---

## 14. Conclusion

Le cadre de delivery doit permettre de travailler vite sans sacrifier la clarté, la qualité ni la traçabilité.

Ce document définit une base de fonctionnement disciplinée, compatible avec un projet piloté par documentation, agents spécialisés et validations explicites.

