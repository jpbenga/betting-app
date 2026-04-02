# Component Inventory & Priority

## 1. Objet du document

Ce document inventorie les composants nécessaires au produit et les classe par type, criticité et horizon de mise en œuvre.

Il a pour rôle de :
- transformer les screen specs et le design system en liste exploitable de composants,
- distinguer les composants de base, composés et métier,
- identifier les composants indispensables au MVP,
- préparer la future phase de spécification détaillée des composants,
- soutenir la priorisation du travail design et build.

Il ne constitue pas encore la documentation détaillée de chaque composant. Il sert de cartographie et de cadre de priorité.

---

## 2. Principes de priorisation

### 2.1 Prioriser par valeur produit
Un composant est prioritaire s’il soutient un parcours cœur ou un écran à forte valeur.

### 2.2 Prioriser par récurrence
Un composant réutilisé dans plusieurs écrans doit être traité tôt.

### 2.3 Prioriser par risque de cohérence
Un composant métier sensible doit être stabilisé tôt pour éviter une fragmentation de l’expérience.

### 2.4 Éviter le surdesign initial
Le MVP ne doit pas déclencher la création de composants trop nombreux ou trop sophistiqués avant que leur utilité soit confirmée.

---

## 3. Typologie des composants

Le système de composants du produit peut être structuré selon trois niveaux principaux :
- composants de base,
- composants composés,
- composants métier.

### 3.1 Composants de base
Éléments fondamentaux du système visuel et interactif.

### 3.2 Composants composés
Assemblages récurrents de composants de base utilisés dans plusieurs contextes.

### 3.3 Composants métier
Composants propres au domaine produit : matchs, picks, tickets, contexte, insights, performance.

---

## 4. Niveaux de priorité

### P0 — Indispensable
Composant absolument nécessaire pour démarrer le design détaillé et supporter les parcours cœur du MVP.

### P1 — Très important MVP
Composant fortement recommandé pour un MVP cohérent et crédible.

### P2 — Important mais différable
Composant utile pour enrichir ou stabiliser l’expérience, mais pouvant être traité après les blocs critiques.

### P3 — Ultérieur
Composant ou variante non prioritaire pour le lancement initial.

---

## 5. Inventaire — composants de base

## 5.1 Boutons
- bouton primaire — **P0**
- bouton secondaire — **P0**
- bouton tertiaire / ghost — **P1**
- bouton d’action destructive — **P1**
- bouton icon-only — **P1**
- bouton sticky footer action — **P1**

## 5.2 Champs et entrées
- champ texte simple — **P0**
- champ mot de passe — **P0**
- champ numérique — **P0**
- champ avec helper / erreur — **P0**
- sélecteur simple — **P1**
- contrôle de type chips sélectionnables — **P0**
- toggle / switch — **P2**
- stepper ou contrôles de quantité / nombre — **P2**

## 5.3 Navigation et structure
- tab bar principale — **P0**
- header d’écran — **P0**
- section header — **P0**
- back navigation pattern — **P0**
- tabs secondaires — **P1**
- filtre horizontal scrollable — **P1**

## 5.4 Feedback et statuts
- toast — **P1**
- message inline d’erreur — **P0**
- empty state simple — **P0**
- loading state / skeleton de base — **P1**
- badge de statut — **P1**
- tag informatif — **P1**

## 5.5 Conteneurs visuels
- card de base — **P0**
- list item de base — **P0**
- modal / bottom sheet — **P1**
- divider / separator — **P0**

---

## 6. Inventaire — composants composés

## 6.1 Composants de sélection
- chip group multi-sélection — **P0**
- sélecteur de niveau de risque — **P1**
- sélecteur de style de pari — **P1**
- sélecteur de marchés — **P0**
- filtre de marchés — **P1**

## 6.2 Composants de résumé
- résumé compact de profil onboarding — **P1**
- résumé compact de combiné — **P0**
- résumé compact de ticket — **P1**
- résumé d’insight — **P2**

## 6.3 Composants de feedback contextuel
- bloc message explicatif — **P1**
- bloc d’alerte ou indisponibilité de données — **P1**
- bloc empty state enrichi — **P1**
- confirmation action / validation — **P1**

## 6.4 Composants d’organisation d’information
- section expandable ou reveal pattern — **P2**
- groupe de cartes verticales — **P0**
- panneau de filtres — **P2**
- layout de dashboard modulaire — **P2**

---

## 7. Inventaire — composants métier

## 7.1 Match
- carte match simple — **P0**
- carte match enrichie avec signaux — **P1**
- header de détail match — **P0**
- bloc marchés disponibles — **P0**
- ligne ou carte de marché — **P0**

## 7.2 Pick
- carte pick recommandée — **P0**
- ligne de pick sélectionné — **P0**
- carte pick avec explication courte — **P1**
- carte pick avec niveau de confiance — **P1**
- état “pick retiré / non retenu” si nécessaire — **P2**

## 7.3 Contexte et explicabilité
- bloc de justification — **P0**
- bloc de contexte match — **P1**
- item de signal contextuel — **P1**
- résumé “pourquoi ce pick” — **P1**

## 7.4 Combiné
- carte combiné en cours — **P0**
- liste des picks du combiné — **P0**
- résumé de cote finale — **P0**
- barre d’action de validation — **P0**
- paramètres de personnalisation du combiné — **P1**

## 7.5 Ticket
- carte ticket actif — **P0**
- détail ticket — **P0**
- ligne de statut par pick — **P1**
- indicateur de progression ticket — **P1**
- état ticket terminé — **P1**

## 7.6 Historique
- carte ticket historique — **P1**
- liste historique avec filtres — **P2**
- bloc de détail ticket historique — **P1**

## 7.7 Insights et performance
- carte insight personnalisée — **P1**
- résumé de marché favori / performant — **P1**
- bloc de feedback utilisateur — **P1**
- visualisation de performance simple — **P2**
- visualisation plus avancée — **P3**

## 7.8 Profil et préférences
- carte préférence editable — **P1**
- résumé de profil utilisateur — **P1**
- section notifications / réglages — **P2**

---

## 8. Composants indispensables pour lancer le maquettage MVP

Les composants suivants doivent être traités en premier car ils structurent les parcours principaux :
- tab bar principale,
- header d’écran,
- card de base,
- champ texte / champ numérique,
- message d’erreur,
- chip group multi-sélection,
- sélecteur de marchés,
- carte match simple,
- carte pick recommandée,
- bloc de justification,
- header de détail match,
- bloc marchés disponibles,
- carte combiné en cours,
- liste des picks du combiné,
- résumé de cote finale,
- barre d’action de validation,
- carte ticket actif,
- détail ticket,
- empty state simple.

---

## 9. Composants critiques pour la cohérence produit

Certains composants auront un impact très fort sur la cohérence perçue du produit et doivent donc être traités avec une attention particulière :
- carte match,
- carte pick,
- bloc de justification,
- bloc de contexte,
- carte combiné,
- carte ticket,
- carte insight,
- système de filtres.

Ce sont eux qui donneront la “signature” du produit.

---

## 10. Ordre de travail recommandé

### Phase 1 — Socle de base
- boutons,
- champs,
- tab bar,
- header,
- cartes de base,
- états simples,
- feedback minimum.

### Phase 2 — Parcours cœur MVP
- carte match,
- ligne de marché,
- carte pick,
- bloc de justification,
- composants de combiné,
- composants de ticket.

### Phase 3 — Personnalisation et enrichissement
- blocs de contexte,
- préférences éditables,
- éléments de confiance,
- composants historiques,
- premiers composants insights.

### Phase 4 — Raffinement
- variantes plus riches,
- visualisations avancées,
- filtres complexes,
- patterns secondaires.

---

## 11. Conséquences pour la suite documentaire

À partir de cet inventaire, les documents suivants pourront être créés :
- component specification sheets,
- component states and variants,
- design-build mapping,
- design backlog,
- Flutter UI implementation plan.

---

## 12. Risques à éviter

- vouloir créer tous les composants en même temps,
- concevoir des composants sans usage clair,
- laisser les composants métier émerger de façon opportuniste écran par écran,
- multiplier les variantes trop tôt,
- sous-documenter les composants critiques.

---

## 13. Conclusion

Ce document transforme le design system fondationnel en plan d’inventaire et de priorisation.

Il permet d’aborder la suite du travail de manière industrielle, en distinguant clairement ce qui est indispensable au MVP, ce qui structure l’identité produit et ce qui peut être différé sans mettre en risque la cohérence de l’expérience.

