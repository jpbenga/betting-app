# Data Strategy & Dependencies

## 1. Objet du document

Ce document définit la stratégie de données du projet et cadre les dépendances externes liées à l’alimentation du produit.

Il a pour rôle de :
- clarifier les besoins en données,
- structurer les grandes familles de données utiles au produit,
- définir les priorités data du MVP,
- expliciter les types de dépendances attendues,
- poser les exigences applicables aux futurs fournisseurs de données,
- préparer un futur benchmark sans figer trop tôt les choix de fournisseurs.

Il ne constitue pas encore un choix définitif d’API ou de prestataires. Il sert de document de cadrage stratégique et fonctionnel.

---

## 2. Intention

Le produit repose fortement sur la qualité de la donnée.

La crédibilité, la personnalisation, l’explicabilité, le suivi des tickets et la valeur perçue de l’application dépendent directement de :
- la disponibilité des données,
- leur qualité,
- leur fraîcheur,
- leur cohérence,
- leur bonne intégration dans le système.

La stratégie data doit donc être pensée comme un pilier du produit, et non comme un simple sujet technique secondaire.

---

## 3. Principes directeurs

### 3.1 Crédibilité avant abondance
Il vaut mieux peu de données fiables, cohérentes et lisibles qu’un grand volume de données mal maîtrisées.

### 3.2 Qualité avant sophistication
Les usages les plus critiques du MVP doivent être alimentés par des données robustes avant toute ambition de raffinement avancé.

### 3.3 Explicabilité avant opacité
Les données exploitées pour recommander ou expliquer doivent pouvoir être reliées à une logique compréhensible.

### 3.4 Découplage entre sources externes et modèle interne
Le produit ne doit pas dépendre directement du modèle brut d’un fournisseur externe.

### 3.5 Gestion explicite de l’incomplétude
Le système doit être capable de fonctionner avec des données partielles ou manquantes sans dégrader brutalement l’expérience.

### 3.6 Priorisation MVP stricte
Toutes les données souhaitables ne doivent pas être traitées comme indispensables au lancement.

### 3.7 Traçabilité des sources et usages
Les données critiques, leurs usages et leurs dépendances doivent être suffisamment documentés pour permettre le diagnostic et l’évolution du produit.

---

## 4. Grandes familles de données

## 4.1 Données sportives de base
Ces données structurent le produit au niveau le plus fondamental.

Exemples :
- compétition,
- saison,
- journée,
- match,
- équipes,
- date / heure,
- statut du match,
- score,
- résultat final.

## 4.2 Données de marchés et de cotes
Ces données alimentent directement le cœur fonctionnel du produit.

Exemples :
- type de marché,
- sélection,
- cote,
- disponibilité du marché,
- mise à jour temporelle des cotes.

## 4.3 Données de contexte
Ces données enrichissent la compréhension des recommandations et renforcent le “sens” du produit.

Exemples :
- météo,
- blessures,
- suspensions,
- fatigue,
- compétitions européennes,
- changement d’entraîneur,
- mercato,
- contexte institutionnel ou financier significatif.

## 4.4 Données utilisateur
Ces données permettent la personnalisation et le suivi individuel.

Exemples :
- profil utilisateur,
- préférences déclarées,
- marchés favoris,
- niveau de risque,
- tickets validés,
- historique de comportement,
- picks ajoutés ou retirés.

## 4.5 Données calculées et enrichies
Ces données sont produites par le système à partir des données brutes et de la logique métier.

Exemples :
- score de recommandation,
- niveau de pertinence,
- niveau de confiance,
- agrégats de performance,
- insights personnalisés,
- tendances comportementales.

## 4.6 Données analytiques et événements produit
Ces données servent au pilotage, à l’amélioration continue et à la compréhension des usages.

Exemples :
- événements de consultation,
- événements d’ajout / retrait,
- validation de ticket,
- consultation des insights,
- modifications de préférences.

---

## 5. Données indispensables au MVP

Les données suivantes doivent être considérées comme indispensables au MVP :
- matchs de Ligue 1,
- calendrier,
- horaires,
- statut des matchs,
- scores,
- équipes,
- marchés retenus au MVP,
- cotes associées,
- profil utilisateur,
- préférences déclarées,
- historique des tickets,
- événements de base liés aux choix utilisateur,
- premières données nécessaires au moteur de recommandation explicable.

Sans ces données, le produit ne peut pas délivrer sa proposition de valeur principale.

---

## 6. Données importantes mais non bloquantes pour le MVP

Les données suivantes sont très utiles mais ne doivent pas toutes être considérées comme bloquantes pour démarrer :
- météo,
- blessures,
- suspensions,
- fatigue liée au calendrier,
- impact des compétitions européennes,
- changement d’entraîneur,
- mouvements de mercato,
- signaux institutionnels ou financiers contextualisés,
- visualisations analytiques plus riches.

Ces données devront être priorisées avec discernement selon leur valeur perçue, leur fiabilité et leur coût d’intégration.

---

## 7. Dépendances data externes attendues

Le projet dépendra à terme de plusieurs types de sources externes.

## 7.1 Fournisseur principal de données sportives
Ce fournisseur devra idéalement couvrir :
- compétitions,
- matchs,
- calendrier,
- statuts,
- résultats,
- informations d’équipes.

## 7.2 Fournisseur de marchés et de cotes
Ce fournisseur devra idéalement couvrir :
- marchés du MVP,
- sélections,
- cotes,
- timestamps de mise à jour,
- disponibilité par match.

## 7.3 Fournisseurs ou sources de contexte
Selon la stratégie retenue plus tard, plusieurs types de sources pourront être nécessaires pour enrichir le produit :
- météo,
- blessures,
- suspensions,
- contexte d’équipe,
- autres signaux crédibles.

## 7.4 Sources internes produit
Le produit générera lui-même certaines données via :
- comportement utilisateur,
- recommandations calculées,
- tickets,
- historique,
- agrégats d’insights.

---

## 8. Exigences attendues des futurs fournisseurs

Les futurs fournisseurs ou sources devront être évalués selon des critères clairs.

### 8.1 Couverture fonctionnelle
- couverture Ligue 1,
- compatibilité avec les marchés ciblés,
- richesse du schéma de données utile au produit.

### 8.2 Qualité et fraîcheur
- actualisation adaptée au besoin,
- cohérence des données,
- stabilité du flux,
- timestamping clair.

### 8.3 Intégrabilité
- API exploitable,
- documentation claire,
- structure de réponse cohérente,
- facilité de normalisation.

### 8.4 Robustesse opérationnelle
- disponibilité raisonnable,
- gestion des erreurs acceptable,
- prévisibilité du comportement des endpoints ou flux.

### 8.5 Évolutivité
- possibilité de couvrir d’autres championnats plus tard,
- possibilité d’ajouter des marchés ou données supplémentaires,
- soutenabilité de l’intégration dans le temps.

### 8.6 Viabilité économique et contractuelle
- coût soutenable,
- modèle d’usage compatible avec le projet,
- dépendance acceptable au fournisseur.

---

## 9. Stratégie d’ingestion

## 9.1 Principe général
Toutes les données utiles au produit doivent faire l’objet d’une stratégie d’ingestion adaptée à leur nature.

## 9.2 Différenciation par type de donnée
Les fréquences et modes de rafraîchissement devront être adaptés selon qu’il s’agit de :
- données quasi statiques,
- données événementielles,
- données régulièrement mises à jour,
- données contextuelles plus opportunistes.

## 9.3 Exigences minimales
La stratégie d’ingestion devra prévoir :
- récupération planifiée ou déclenchée selon les cas,
- horodatage des données,
- contrôle minimal de cohérence,
- gestion des erreurs,
- gestion des données absentes ou retardées,
- logique de repli si nécessaire.

---

## 10. Stratégie de normalisation

## 10.1 Principe
Les données externes doivent être transformées dans un modèle interne stable avant leur exploitation par le produit.

## 10.2 Objectifs de la normalisation
- réduire le couplage fournisseur,
- unifier les traitements,
- stabiliser les usages applicatifs,
- faciliter les évolutions futures,
- rendre les règles métier plus lisibles.

## 10.3 Conséquence produit
L’application mobile et les couches métier ne doivent pas dépendre directement des formats natifs de fournisseurs externes.

---

## 11. Données alimentant la personnalisation et la recommandation

## 11.1 Données déclaratives
- marchés préférés,
- style de pari,
- niveau de risque,
- cote cible,
- nombre de sélections préféré.

## 11.2 Données comportementales
- picks consultés,
- picks ajoutés,
- picks retirés,
- tickets validés,
- préférences modifiées,
- récurrence d’usage,
- réactions implicites aux recommandations.

## 11.3 Données calculées
- performance par marché,
- comportement par type de combiné,
- signaux de préférence observée,
- évolution du profil utilisateur.

## 11.4 Principe de prudence
La personnalisation doit être progressive, explicable et soutenue par des signaux suffisamment fiables.

---

## 12. Qualité de donnée et gestion des risques

## 12.1 Risques principaux
- donnée manquante,
- donnée incohérente,
- donnée obsolète,
- conflit entre sources,
- décalage temporel,
- dépendance excessive à une seule source,
- bruit contextuel excessif.

## 12.2 Réponse stratégique
Le système devra être conçu pour :
- supporter l’incomplétude,
- éviter d’exposer des informations peu fiables comme des certitudes,
- limiter les usages critiques dépendant d’une donnée fragile,
- rendre la fraîcheur visible quand c’est utile,
- conserver une cohérence produit même en mode dégradé.

---

## 13. Priorisation data du MVP

## 13.1 Niveau 1 — strictement indispensable
- données de matchs,
- données équipes,
- statuts et scores,
- marchés MVP,
- cotes,
- profil utilisateur,
- tickets,
- historique minimal,
- événements de comportement essentiels.

## 13.2 Niveau 2 — forte valeur, mais différable selon effort
- premiers blocs de contexte,
- signaux enrichis de recommandation,
- performance utilisateur agrégée,
- premiers insights personnalisés structurés.

## 13.3 Niveau 3 — enrichissement futur
- couverture plus large des signaux contextuels,
- enrichissement analytique avancé,
- multi-source sophistiquée,
- profondeur historique ou live plus importante.

---

## 14. Questions ouvertes

Les questions suivantes restent à traiter dans un second temps :
- benchmark réel des fournisseurs,
- stratégie mono-source ou multi-source,
- choix effectif des API,
- fréquence exacte de rafraîchissement par type de donnée,
- niveau de profondeur historique nécessaire,
- degré de live requis au lancement,
- niveau d’exploitation MVP des données contextuelles enrichies.

---

## 15. Conséquences pour la suite du projet

Cette stratégie data conditionnera directement :
- le backlog technique,
- la priorisation du moteur de recommandation,
- le design de certains écrans,
- les screen states,
- la crédibilité du produit,
- la robustesse de l’expérience utilisateur.

---

## 16. Conclusion

La stratégie de données est un pilier central du produit.

Elle doit permettre d’alimenter l’application de manière crédible, stable et explicable, tout en préservant une approche disciplinée du MVP.

Ce document fixe le cadre de travail pour les choix futurs de fournisseurs, la structuration du modèle interne et la priorisation des données utiles au produit.

