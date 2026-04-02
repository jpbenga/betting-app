# Operating Model — Équipe d’agents, orchestration et gouvernance

## 1. Objet du document

Ce document décrit le modèle opératoire du projet.

Il a pour rôle de définir :
- la composition de l’équipe d’agents,
- les responsabilités de chaque rôle,
- la logique d’orchestration,
- les points de validation humaine,
- la manière dont les travaux passent d’un rôle à l’autre.

Ce document ne décrit pas le backlog détaillé ni les choix d’architecture logicielle. Il décrit la façon de faire fonctionner le projet.

---

## 2. Intention

Le projet doit être développé avec l’IA comme levier de production, sans renoncer à la rigueur de delivery.

L’objectif n’est pas de laisser un agent unique produire le produit de bout en bout sans contrôle. L’objectif est de constituer une équipe d’agents spécialisés, orchestrés dans un cadre clair, avec des validations humaines explicites.

Le modèle doit rester compatible avec une approche inspirée d’ITIL 4 et du Lean :
- recherche de valeur,
- limitation du gaspillage,
- clarté des responsabilités,
- amélioration continue,
- contrôle des changements,
- qualité intégrée au processus.

---

## 3. Principes directeurs

### 3.1 L’humain garde la décision
Les agents préparent, proposent, structurent, rédigent, analysent et produisent. La validation des décisions structurantes reste humaine.

### 3.2 Les rôles sont spécialisés
Chaque agent a un rôle précis. On évite l’agent “fourre-tout” qui mélange produit, design, technique, QA et gouvernance.

### 3.3 Les handoffs doivent être explicites
Chaque livrable doit avoir :
- un propriétaire,
- un statut,
- des critères de sortie,
- un destinataire clair.

### 3.4 La documentation fait partie de la production
Un travail non documenté n’est pas considéré comme stabilisé.

### 3.5 La qualité est intégrée tôt
La QA, la sécurité, l’observabilité et l’analytique ne doivent pas intervenir uniquement à la fin.

---

## 4. Rôle du sponsor humain

Le porteur du projet agit comme :
- sponsor produit,
- arbitre des décisions structurantes,
- garant de la vision,
- validateur des livrables critiques,
- point de contrôle avant les engagements importants.

Le sponsor n’a pas vocation à produire tout lui-même. Il pilote, tranche et valide.

---

## 5. Structure cible de l’équipe d’agents

## 5.1 Pôle pilotage

### Agent Orchestrateur
Responsabilités :
- distribuer le travail entre agents,
- s’assurer que les dépendances sont couvertes,
- vérifier qu’un sujet est traité dans le bon document,
- préparer les séquences de travail,
- remonter les arbitrages nécessaires au sponsor.

### Agent Delivery / Project Manager
Responsabilités :
- piloter l’avancement,
- suivre les tickets,
- vérifier les états et les handoffs,
- préparer les lots,
- aider à la coordination entre build, QA, design et run.

## 5.2 Pôle produit

### Agent Product Manager
Responsabilités :
- structurer la vision produit,
- prioriser,
- cadrer le MVP,
- préparer les epics et besoins,
- maintenir la cohérence globale du produit.

### Agent Business Analyst
Responsabilités :
- détailler les règles métier,
- clarifier les cas d’usage,
- documenter les flux,
- identifier les cas limites,
- préparer les critères d’acceptation avec le PM et la QA.

## 5.3 Pôle design

### Agent UX Strategist
Responsabilités :
- définir les principes d’expérience,
- structurer les parcours,
- organiser l’architecture d’information,
- veiller à l’intuitivité et à la lisibilité.

### Agent UI Designer / Design System
Responsabilités :
- définir la grammaire visuelle,
- créer les fondations du design system,
- formaliser les composants,
- assurer la cohérence visuelle entre les écrans.

### Agent UX Writing
Responsabilités :
- définir les libellés,
- formuler les messages d’aide,
- harmoniser les microcopies,
- contribuer à la clarté et à la crédibilité de l’interface.

## 5.4 Pôle build

### Agent Flutter Lead
Responsabilités :
- structurer l’application mobile,
- définir les conventions de développement mobile,
- produire ou relire les spécifications front,
- garantir la cohérence d’implémentation côté app.

### Agent Backend Lead
Responsabilités :
- cadrer la logique serveur,
- structurer les APIs,
- veiller à la cohérence métier,
- préparer les interfaces entre données, recommandations et app.

### Agent Data / Recommendation Lead
Responsabilités :
- cadrer les besoins en données,
- structurer les signaux de personnalisation,
- définir la logique de recommandation,
- garantir l’explicabilité des résultats produits.

## 5.5 Pôle qualité, exploitation et confiance

### Agent QA Lead
Responsabilités :
- préparer la stratégie de test,
- rédiger les cas de recette,
- définir les vérifications de non-régression,
- s’assurer que les critères d’acceptation sont testables.

### Agent Analytics / Perf Lead
Responsabilités :
- cadrer la mesure produit,
- définir les événements à tracer,
- préparer la logique d’analyse comportementale,
- soutenir la mesure de la personnalisation et de la rétention.

### Agent Security / Infra Lead
Responsabilités :
- cadrer les exigences de sécurité,
- définir les attentes sur les environnements,
- sécuriser les accès et secrets,
- participer aux exigences de déploiement et de gouvernance technique.

---

## 6. Modèle d’orchestration

## 6.1 Principe général
Le projet suit une logique de chaîne de valeur :
- cadrage,
- conception,
- spécification,
- build,
- vérification,
- validation,
- release,
- suivi.

Chaque phase peut mobiliser plusieurs agents, mais les responsabilités doivent rester claires.

## 6.2 Séquence type
1. Le sponsor exprime un besoin ou valide une priorité.
2. L’Agent PM et l’Agent BA cadrent le besoin.
3. L’Agent UX et l’Agent UI définissent la réponse d’expérience et les composants concernés.
4. Les leads techniques cadrent l’implémentation.
5. L’Agent QA prépare les cas de test et les critères de validation.
6. Le build est produit.
7. Les revues sont réalisées.
8. La recette est menée.
9. Le sponsor valide.
10. Le lot est préparé pour release.

---

## 7. Gates de validation humaine

Les décisions ou passages suivants doivent donner lieu à validation humaine explicite :
- validation d’un périmètre ou d’une décision structurante,
- validation des maquettes clés,
- validation d’un changement de logique métier sensible,
- validation avant release d’un lot significatif,
- validation des documents de référence.

Le projet ne doit pas fonctionner en autopilot complet.

---

## 8. Typologie des livrables attendus

Chaque agent peut produire l’un ou plusieurs des livrables suivants :
- document de cadrage,
- user flow,
- spécification d’écran,
- règle métier,
- ticket détaillé,
- proposition de composant,
- plan de test,
- checklist de release,
- recommandation de décision,
- mise à jour documentaire.

Chaque livrable doit préciser :
- son propriétaire,
- son statut,
- sa finalité,
- sa prochaine étape.

---

## 9. Modèle de responsabilité recommandé

Une logique simple de type RACI allégé peut être utilisée.

Exemple :
- Sponsor : approuve les arbitrages structurants.
- PM : responsable de la cohérence produit.
- BA : responsable du détail fonctionnel.
- UX/UI : responsables de la qualité de conception d’expérience et d’interface.
- Leads techniques : responsables des choix de mise en œuvre dans leur périmètre.
- QA : responsable de la validation qualité.
- Delivery : responsable de la fluidité du cycle de travail.

---

## 10. Lien avec le run et le build

Le projet devra distinguer :
- le build, pour produire les nouvelles fonctionnalités,
- le run, pour gérer les anomalies, corrections et stabilisation.

Cette distinction devra être reflétée dans le backlog, le workflow de tickets et la préparation des releases.

---

## 11. Risques à éviter

- agent unique responsable de tout,
- absence de validation humaine,
- maquettes insuffisamment cadrées avant build,
- tickets trop vagues,
- critères d’acceptation absents,
- confusion entre cadrage, design, implémentation et validation,
- documentation non tenue à jour.

---

## 12. Conclusion

Le projet doit fonctionner comme une équipe structurée, même si cette équipe est largement constituée d’agents IA.

Le but n’est pas seulement de produire vite. Le but est de produire de manière claire, robuste, traçable et soutenable.

Ce modèle opératoire pose le cadre de cette organisation.

