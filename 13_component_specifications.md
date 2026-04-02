# Component Specifications

## 1. Objet du document

Ce document décrit les composants critiques du produit avec un niveau de détail suffisant pour préparer :
- le maquettage détaillé,
- la formalisation des variantes,
- le mapping design-build,
- l’implémentation Flutter.

Il ne couvre pas encore l’ensemble des composants du système. Il se concentre sur les composants structurants du MVP et des parcours cœur.

---

## 2. Structure standard d’une component spec

Chaque composant doit être décrit avec les rubriques suivantes :
- nom du composant,
- rôle,
- contexte d’usage,
- contenu,
- variantes,
- états,
- comportements,
- règles métier visibles,
- contraintes UX/UI,
- dépendances.

---

## 3. Composants critiques

## 3.1 Tab Bar principale

### Rôle
Permettre l’accès rapide aux zones principales du produit.

### Contexte d’usage
Navigation persistante de premier niveau.

### Contenu
- icône,
- label,
- état actif,
- état inactif.

### Variantes
- standard,
- avec indicateur contextuel si retenu plus tard.

### États
- active,
- inactive,
- pressed,
- disabled si nécessaire.

### Comportements
- changement d’écran,
- feedback visuel immédiat,
- cohérence avec la navigation globale.

### Contraintes UX/UI
- lisibilité forte,
- hiérarchie claire de l’onglet actif,
- pas de surcharge visuelle.

---

## 3.2 Header d’écran

### Rôle
Structurer l’entrée d’un écran et installer le contexte.

### Contexte d’usage
Presque tous les écrans principaux.

### Contenu
- titre,
- sous-titre éventuel,
- action secondaire éventuelle,
- back navigation selon le cas.

### Variantes
- header simple,
- header avec sous-titre,
- header avec action,
- header de détail.

### États
- standard,
- chargé partiellement,
- données indisponibles selon écran.

### Contraintes UX/UI
- hiérarchie claire,
- tension visuelle premium,
- bonne respiration mobile.

---

## 3.3 Button

### Rôle
Déclencher une action claire.

### Variantes
- primaire,
- secondaire,
- tertiaire,
- destructive,
- icon-only,
- sticky action button.

### États
- default,
- pressed,
- disabled,
- loading,
- success si nécessaire localement.

### Contraintes UX/UI
- forte lisibilité,
- hit area confortable,
- rôle immédiatement compréhensible.

---

## 3.4 Input Field

### Rôle
Permettre la saisie ou la sélection structurée.

### Variantes
- texte,
- numérique,
- mot de passe,
- avec helper,
- avec erreur.

### États
- empty,
- filled,
- focused,
- error,
- disabled.

### Contraintes UX/UI
- clarté du label,
- feedback d’erreur non agressif,
- compatibilité mobile forte.

---

## 3.5 Chip Group / Selector

### Rôle
Permettre une sélection rapide de marchés, préférences ou filtres.

### Contexte d’usage
Onboarding, préférences, filtres, combiné.

### Variantes
- single select,
- multi select,
- filter chips.

### États
- unselected,
- selected,
- pressed,
- disabled.

### Comportements
- sélection immédiate,
- mise à jour visuelle claire,
- support des sélections multiples si nécessaire.

### Contraintes UX/UI
- lecture rapide,
- surface tactile confortable,
- hiérarchie cohérente avec les autres contrôles de sélection.

---

## 3.6 Match Card

### Rôle
Présenter un match de manière compacte et exploitable.

### Contexte d’usage
Home, liste des matchs, modules de recommandation.

### Contenu
- équipes,
- date / heure,
- statut,
- signal contextuel éventuel,
- CTA implicite ou explicite vers le détail.

### Variantes
- simple,
- enrichie avec recommandation,
- enrichie avec signaux contextuels,
- enrichie avec disponibilité des marchés.

### États
- standard,
- highlighted,
- loading,
- unavailable.

### Comportements
- tap vers détail match,
- éventuel accès rapide à une action secondaire.

### Règles métier visibles
La carte doit donner une lecture claire du match sans noyer l’utilisateur.

### Contraintes UX/UI
- très forte importance sur la cohérence visuelle,
- composant signature du produit,
- scanabilité maximale.

---

## 3.7 Market Row / Market Card

### Rôle
Présenter un marché et sa ou ses options de manière lisible.

### Contexte d’usage
Détail match.

### Contenu
- type de marché,
- sélection possible,
- cote,
- indicateur éventuel de pertinence ou de recommandation.

### Variantes
- row simple,
- version recommandée,
- version avec explication courte.

### États
- available,
- unavailable,
- selected,
- highlighted.

### Contraintes UX/UI
- lisibilité des cotes,
- séparation claire entre marché et recommandation,
- pas de confusion entre information et action.

---

## 3.8 Pick Card

### Rôle
Présenter une recommandation de pick de manière crédible et exploitable.

### Contexte d’usage
Home, détail match, modules de recommandation.

### Contenu
- match,
- marché,
- sélection,
- cote,
- niveau de confiance ou de pertinence si retenu,
- explication courte,
- action d’ajout.

### Variantes
- compacte,
- standard,
- enrichie avec explication,
- enrichie avec confiance,
- version sélectionnée.

### États
- standard,
- selected,
- added,
- unavailable,
- loading.

### Comportements
- ajout au combiné,
- ouverture d’explication détaillée,
- navigation éventuelle vers détail match.

### Règles métier visibles
Chaque pick présenté doit être compréhensible et justifiable.

### Contraintes UX/UI
- composant très critique pour la crédibilité,
- ne doit ni ressembler à une bannière publicitaire, ni à un simple item technique.

---

## 3.9 Justification Block

### Rôle
Donner du sens à la recommandation affichée.

### Contexte d’usage
Pick card enrichie, détail match, ticket rétrospectif si pertinent.

### Contenu
- phrase ou bloc d’explication,
- signal(s) support,
- formulation lisible,
- ton crédible.

### Variantes
- micro justification,
- justification standard,
- justification enrichie multi-signaux.

### États
- disponible,
- partielle,
- absente.

### Comportements
- peut être inline ou expandable selon arbitrage futur.

### Contraintes UX/UI
- composant stratégique pour le positionnement produit,
- doit rester synthétique,
- ne pas créer un mur de texte.

---

## 3.10 Context Block

### Rôle
Restituer les signaux contextuels d’un match ou d’un pick.

### Contexte d’usage
Détail match principalement.

### Contenu
- météo,
- blessures,
- fatigue,
- changement d’entraîneur,
- signal institutionnel pertinent,
- autre contexte crédible selon disponibilité.

### Variantes
- bloc compact,
- liste de signaux,
- version priorisée avec 2 à 3 signaux clés.

### États
- contexte riche,
- contexte partiel,
- contexte indisponible.

### Comportements
- mise en avant des signaux les plus utiles,
- possibilité d’approfondir plus tard si retenu.

### Contraintes UX/UI
- ne pas surcharger,
- rendre le contexte intelligible,
- maintenir un bon niveau de hiérarchie.

---

## 3.11 Combo Card / Combiné en cours

### Rôle
Rendre visible l’état courant de la sélection utilisateur.

### Contexte d’usage
Home, écran combiné, raccourcis de reprise.

### Contenu
- nombre de picks,
- cote totale,
- résumé de sélection,
- statut du combiné,
- CTA principal.

### Variantes
- compacte,
- détaillée,
- sticky summary si nécessaire.

### États
- vide,
- partiellement rempli,
- prêt à validation.

### Comportements
- accès rapide au détail du combiné,
- mise à jour dynamique après ajout/retrait.

### Contraintes UX/UI
- doit donner un fort sentiment de contrôle,
- composant central du produit.

---

## 3.12 Selected Pick Row

### Rôle
Afficher un pick déjà ajouté dans le combiné.

### Contexte d’usage
Écran combiné, ticket.

### Contenu
- match,
- marché,
- sélection,
- cote,
- action de retrait si autorisée,
- statut selon contexte.

### Variantes
- éditable,
- verrouillée,
- version ticket validé.

### États
- normal,
- removed pending,
- locked,
- resolved si utilisé dans ticket.

### Contraintes UX/UI
- lecture ultra claire,
- action de retrait sans ambiguïté,
- cohérence avec pick card.

---

## 3.13 Odds Summary / Résumé de cote

### Rôle
Afficher la cote finale ou la valeur consolidée d’un combiné.

### Contexte d’usage
Écran combiné, ticket.

### Contenu
- cote totale,
- nombre de sélections,
- niveau de risque éventuel.

### Variantes
- compacte,
- hero summary,
- sticky bottom summary.

### États
- valeur normale,
- indisponible,
- recalcul en cours.

### Contraintes UX/UI
- chiffres très lisibles,
- rôle central dans le scan visuel.

---

## 3.14 Ticket Card

### Rôle
Présenter un ticket actif ou passé de manière compréhensible.

### Contexte d’usage
Home, ticket, historique.

### Contenu
- statut global,
- nombre de picks,
- résultat ou progression,
- accès au détail.

### Variantes
- ticket actif,
- ticket terminé,
- ticket historique compact.

### États
- pending,
- in progress,
- completed,
- data partial.

### Comportements
- navigation vers détail,
- mise à jour du statut selon contexte.

### Contraintes UX/UI
- le ticket doit être perçu comme un objet produit clair, même sans prise de pari réelle.

---

## 3.15 Ticket Detail Block

### Rôle
Structurer le détail d’un ticket validé.

### Contenu
- résumé global,
- liste des picks,
- statut par pick,
- issue finale si disponible.

### Variantes
- actif,
- terminé,
- historique.

### États
- ticket en attente,
- en cours,
- terminé,
- données live partielles.

### Contraintes UX/UI
- rendre la progression lisible,
- ne pas créer une surcharge informationnelle.

---

## 3.16 Insight Card

### Rôle
Restituer un enseignement personnalisé de manière actionnable.

### Contexte d’usage
Écran insights / performance, home éventuellement plus tard.

### Contenu
- insight principal,
- donnée ou tendance support,
- éventuelle recommandation ou lecture utile.

### Variantes
- insight simple,
- insight avec donnée chiffrée,
- insight avec suggestion d’ajustement.

### États
- disponible,
- insuffisance de données,
- indisponible.

### Contraintes UX/UI
- doit être utile, lisible et non culpabilisante,
- conserver un ton d’accompagnement crédible.

---

## 3.17 Preference Card

### Rôle
Afficher et permettre l’édition des préférences clés.

### Contexte d’usage
Profil, préférences.

### Contenu
- nom de préférence,
- valeur actuelle,
- action d’édition ou contrôle direct.

### Variantes
- lecture seule,
- editable inline,
- editable via navigation secondaire.

### États
- valeur standard,
- modification en cours,
- sauvegarde réussie,
- erreur.

### Contraintes UX/UI
- maintenir une sensation de simplicité,
- ne pas transformer le profil en écran technique lourd.

---

## 4. Composants à spécifier ensuite

Les composants suivants pourront faire l’objet d’une seconde vague de spécification :
- filtres avancés,
- visualisations de performance,
- notifications détaillées,
- composants de loading plus avancés,
- patterns d’empty states enrichis,
- composants d’expansion contextuelle.

---

## 5. Critères de bonne spécification

Une component spec est jugée exploitable si elle permet :
- au design de produire des variantes cohérentes,
- au build de comprendre le rôle et les états,
- au produit de vérifier la cohérence métier,
- à la QA d’identifier les comportements attendus.

---

## 6. Conclusion

Ce document pose la première vague de spécifications des composants critiques du produit.

Il doit servir de base aux maquettes détaillées, à la cartographie des variantes et au futur handoff design-build.

