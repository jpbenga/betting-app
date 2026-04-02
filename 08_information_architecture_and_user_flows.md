# Information Architecture & User Flows

## 1. Objet du document

Ce document traduit la vision produit et les fondations UX/UI en structure d’expérience concrète.

Il définit :
- l’architecture d’information,
- les grandes familles d’écrans,
- les parcours principaux,
- les relations entre modules,
- la logique de navigation,
- les dépendances entre flux.

Il ne remplace ni le PRD ni les screen specs. Il sert de pont entre le cadrage produit et la conception détaillée des écrans.

---

## 2. Intention

L’objectif est d’organiser le produit pour que l’utilisateur puisse :
- comprendre rapidement l’application,
- accéder aux informations essentielles sans friction,
- naviguer de façon naturelle entre analyse, sélection, ticket et suivi,
- retrouver facilement ses données et ses performances,
- ressentir une continuité cohérente entre tous les écrans.

L’architecture d’information doit soutenir à la fois :
- la lisibilité,
- la fluidité,
- la crédibilité,
- la personnalisation,
- la rétention.

---

## 3. Principes structurants

### 3.1 Priorité aux parcours cœur
Les premiers flux à optimiser sont :
- onboarding,
- découverte des matchs,
- consultation des picks,
- construction de combiné,
- validation et suivi de ticket,
- consultation de l’historique et des insights.

### 3.2 Navigation simple, profondeur maîtrisée
Le produit doit éviter les architectures trop profondes ou trop fragmentées. L’utilisateur doit atteindre les écrans à forte valeur en peu d’étapes.

### 3.3 Continuité entre exploration et action
Le passage entre consulter, comprendre, sélectionner et suivre doit être fluide.

### 3.4 Personnalisation visible mais non intrusive
Le produit doit faire sentir la personnalisation dans les recommandations et les priorités d’affichage, sans donner une impression de perte de contrôle.

---

## 4. Architecture d’information de haut niveau

Le produit peut être structuré autour des domaines suivants :

### 4.1 Authentification et entrée
- splash,
- connexion,
- inscription,
- récupération d’accès si nécessaire.

### 4.2 Onboarding
- collecte des préférences,
- définition du profil initial,
- première personnalisation.

### 4.3 Exploration des matchs
- home,
- liste des matchs,
- filtres,
- accès aux recommandations.

### 4.4 Analyse et recommandations
- détail match,
- marchés,
- cotes,
- contexte,
- explications,
- picks recommandés.

### 4.5 Construction de sélection
- picks sauvegardés ou en cours,
- combiné,
- ajustements,
- validation du ticket.

### 4.6 Suivi et historique
- ticket en cours,
- tickets passés,
- résultats,
- suivi d’état.

### 4.7 Apprentissage utilisateur
- insights,
- performance personnelle,
- tendances d’usage,
- recommandations futures.

### 4.8 Préférences et compte
- profil,
- préférences de marchés,
- réglages,
- notifications,
- gestion du compte.

---

## 5. Navigation principale recommandée

Une navigation principale mobile devra permettre un accès direct aux zones de valeur récurrente.

Hypothèse recommandée de navigation de premier niveau :
- Home,
- Matchs,
- Combiné / Ticket,
- Historique / Insights,
- Profil.

Cette structure reste une hypothèse de travail et devra être validée ou ajustée au moment des flows détaillés.

---

## 6. Familles d’écrans

## 6.1 Entrée
- Splash
- Connexion
- Inscription

## 6.2 Onboarding
- Bienvenue
- Choix des marchés préférés
- Préférences de style de pari
- Niveau de risque
- Plage de cote / nombre de sélections
- Résumé du profil initial

## 6.3 Home
- vue personnalisée,
- recommandations prioritaires,
- accès rapide aux matchs du jour,
- accès au combiné en cours,
- mise en avant du ticket ou des insights selon contexte.

## 6.4 Matchs
- liste des matchs,
- filtres,
- tri,
- regroupement éventuel par journée ou date.

## 6.5 Détail match
- informations générales,
- marchés,
- cotes,
- contexte,
- explications,
- picks recommandés,
- actions d’ajout à une sélection.

## 6.6 Combiné / sélection
- liste des picks choisis,
- modifications,
- recalcul de cote,
- personnalisation,
- validation du ticket.

## 6.7 Ticket et suivi
- détail du ticket,
- statut global,
- statut par pick,
- progression,
- résultat.

## 6.8 Historique
- liste des tickets passés,
- filtres,
- détail d’un ticket ancien.

## 6.9 Insights / performance
- marchés les plus joués,
- marchés les plus performants,
- comportement utilisateur,
- feedbacks personnalisés.

## 6.10 Profil / préférences
- préférences actuelles,
- modification du profil,
- paramètres compte,
- notifications.

---

## 7. Parcours utilisateurs principaux

## 7.1 Flow A — Premier usage
1. L’utilisateur ouvre l’application.
2. Il crée son compte ou se connecte.
3. Il complète l’onboarding.
4. Il arrive sur une home personnalisée.
5. Il découvre une première sélection de matchs ou de picks.

### Objectif du flow
Installer la compréhension, la confiance et la valeur perçue dès la première session.

---

## 7.2 Flow B — Découverte d’un match et d’un pick
1. L’utilisateur ouvre la home ou la liste des matchs.
2. Il choisit un match.
3. Il consulte les marchés et le contexte.
4. Il lit les recommandations et les explications.
5. Il ajoute un pick à sa sélection.

### Objectif du flow
Transformer une exploration d’information en action utile, sans friction inutile.

---

## 7.3 Flow C — Construction d’un combiné
1. L’utilisateur accède au combiné en cours.
2. Il visualise les picks sélectionnés.
3. Il ajoute ou retire des picks.
4. Il ajuste certains paramètres si le produit le permet.
5. Il valide son ticket.

### Objectif du flow
Donner une sensation de maîtrise, de clarté et de rapidité d’action.

---

## 7.4 Flow D — Suivi d’un ticket
1. L’utilisateur accède à son ticket validé.
2. Il consulte son statut.
3. Il visualise l’avancement par pick.
4. Il revient plus tard pour suivre l’issue finale.

### Objectif du flow
Créer un rendez-vous récurrent avec le produit et renforcer la valeur post-validation.

---

## 7.5 Flow E — Consultation de l’historique
1. L’utilisateur ouvre l’historique.
2. Il consulte ses tickets passés.
3. Il entre dans le détail d’un ticket.
4. Il identifie ce qui a marché ou non.

### Objectif du flow
Renforcer la mémoire produit et la compréhension de son propre comportement.

---

## 7.6 Flow F — Consultation des insights
1. L’utilisateur ouvre sa zone performance / insights.
2. Il découvre des enseignements personnalisés.
3. Il comprend comment le produit apprend de lui.
4. Il ajuste éventuellement ses préférences.

### Objectif du flow
Rendre tangible la promesse de personnalisation et encourager le retour dans l’application.

---

## 8. Dépendances entre flux

Les flux ne sont pas indépendants.

### 8.1 Onboarding → Home personnalisée
La qualité de la première personnalisation dépend directement de l’onboarding.

### 8.2 Détail match → Combiné
Le détail match doit offrir des points d’entrée fluides vers la sélection.

### 8.3 Combiné → Ticket
La validation du ticket doit être une continuité logique, pas une rupture de parcours.

### 8.4 Ticket → Historique
Un ticket terminé doit naturellement nourrir l’historique.

### 8.5 Historique → Insights
Les données passées doivent alimenter les enseignements personnalisés.

### 8.6 Profil → Recommandations futures
Les préférences modifiées doivent influencer les recommandations ultérieures.

---

## 9. Points d’attention UX sur les transitions

Les transitions les plus sensibles du produit sont :
- onboarding vers home,
- détail match vers ajout de pick,
- pick sélectionné vers combiné,
- combiné vers ticket validé,
- ticket terminé vers historique et feedback,
- insights vers modification du profil.

Ces transitions devront faire l’objet d’un soin particulier lors de la conception des écrans.

---

## 10. Navigation secondaire et accès contextuels

Au-delà de la navigation principale, le produit devra probablement utiliser :
- accès contextuels depuis la home,
- CTA dans les cartes match et pick,
- raccourcis vers combiné en cours,
- liens vers détails ou explications,
- accès rapides vers historique ou profil.

Ces accès devront être organisés avec retenue pour éviter la surcharge.

---

## 11. États structurants à cartographier ensuite

Les flows détaillés devront intégrer :
- utilisateur non onboardé,
- absence de match à venir,
- absence de picks recommandés,
- combiné vide,
- ticket en cours,
- ticket terminé,
- historique vide,
- absence d’insights disponibles,
- erreur de récupération de données.

---

## 12. Sorties attendues de ce document

Ce document doit permettre d’ouvrir les chantiers suivants :
- user flows détaillés,
- structure de navigation validée,
- liste consolidée des écrans,
- définition des screen specs,
- préparation des maquettes.

---

## 13. Conclusion

L’architecture d’information et les parcours utilisateurs forment le squelette de l’expérience.

Ce document pose une première structure cohérente entre la vision produit, les besoins métier et l’ambition UX/UI. Il devra être utilisé comme base de travail avant le maquettage détaillé écran par écran.

