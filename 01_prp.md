# PRP — Programme de référence produit

## 1. Objet du document

Le PRP fixe le cap du projet.

Il sert à documenter la vision, les principes directeurs, les invariants, les piliers du produit et le cadre de travail dans lequel les décisions doivent être prises.

Il ne remplace ni le PRD, ni les documents d’architecture, ni les ADR. Il constitue le document de référence de plus haut niveau sur la direction du produit.

---

## 2. Intention du projet

Créer une application mobile de conseil en picks sportifs capable de :
- réduire la pénibilité de l’analyse pré-match,
- personnaliser les recommandations selon le profil utilisateur,
- contextualiser chaque pick pour renforcer la crédibilité,
- permettre la composition de combinés ajustables,
- suivre les tickets dans le temps,
- apprendre de l’historique pour améliorer progressivement la qualité de l’expérience.

Le produit commence sur la Ligue 1 avec un périmètre volontairement maîtrisé.

---

## 3. Vision

Construire un assistant personnel de picks sportifs qui fait gagner du temps, comprend les préférences de l’utilisateur, donne du sens à ses recommandations et devient plus pertinent à mesure que l’utilisateur l’utilise.

---

## 4. Cadre de travail

Le projet doit être conduit dans une logique disciplinée inspirée d’ITIL 4 et du Lean.

Cela implique :
- partir de la valeur utilisateur,
- limiter le gaspillage fonctionnel et technique,
- avancer par itérations maîtrisées,
- documenter ce qui est réellement décidé,
- garder chaque document dans son rôle,
- éviter les choix prématurés ou les généralisations non validées.

---

## 5. Principes non négociables

### 5.1 Le produit conseille, il ne parie pas
L’application ne permet pas de placer un pari. Elle assiste la réflexion et la sélection.

### 5.2 La crédibilité prime
Le produit ne promet pas de gains. Il doit inspirer confiance par la cohérence de ses recommandations et la qualité de leur présentation.

### 5.3 Donner du sens est une obligation produit
Un pick sans explication claire affaiblit la valeur perçue du produit. La contextualisation fait partie du cœur de l’expérience.

### 5.4 La personnalisation est la colonne vertébrale du service
Le produit doit évoluer avec l’utilisateur à partir de ses préférences déclarées et de ses comportements observés.

### 5.5 La scalabilité doit être pensée sans surconcevoir
Le projet doit être extensible, mais sans complexité prématurée. Les choix doivent rester proportionnés au besoin réel du moment.

### 5.6 L’UX/UI est un pilier stratégique
L’expérience doit donner envie de revenir quotidiennement. Elle doit être cohérente, intuitive, moderne, subtile et lisible.

---

## 6. Piliers du produit

### 6.1 Personnalisation
Collecter et exploiter les préférences utilisateur pour adapter les picks, les combinés, les feedbacks et l’expérience globale.

### 6.2 Analyse et contextualisation
Présenter non seulement des marchés et des cotes, mais aussi les signaux utiles à la compréhension des picks.

### 6.3 Crédibilité et explicabilité
Permettre à l’utilisateur de comprendre pourquoi une recommandation apparaît et pourquoi elle peut lui correspondre.

### 6.4 Construction assistée de combinés
Faire du combiné un objet produit central, flexible et personnalisable.

### 6.5 Historique et apprentissage
Utiliser les tickets passés et les comportements utilisateurs pour améliorer les recommandations futures.

### 6.6 Expérience et rétention
Construire une expérience consultable fréquemment, agréable, rapide, lisible et suffisamment forte pour encourager le retour quotidien.

---

## 7. Doctrine IA

### 7.1 Ce que l’IA représente dans le projet
L’IA est un levier majeur de personnalisation, de priorisation, d’explication et de feedback.

### 7.2 Ce que l’IA ne doit pas devenir
L’IA ne doit pas être traitée comme une autorité absolue, un moteur opaque ou une promesse de réussite.

### 7.3 Principe directeur
L’IA doit être visible par sa valeur, pas par son mystère.

---

## 8. Doctrine documentaire

Le projet doit s’appuyer sur une documentation claire, vivante et structurée.

Principes :
- chaque document a un rôle précis,
- rien n’est documenté comme décision tant que ce n’est pas validé,
- les sujets techniques, produit, data et design sont séparés proprement,
- les arbitrages structurants sont consignés dans des ADR,
- la documentation sert de source de vérité opérationnelle.

---

## 9. Périmètre directeur initial

### Inclus
- Ligue 1,
- marchés principaux,
- onboarding utilisateur,
- recommandations de picks,
- combinés personnalisables,
- tickets suivis dans l’application,
- historique utilisateur,
- explications et feedbacks.

### Exclus du périmètre initial
- prise de pari intégrée,
- recommandation de bookmakers,
- autres championnats,
- marchés avancés complexes,
- fonctionnalités communautaires.

---

## 10. Source de vérité et gouvernance

Le projet doit disposer d’un corpus documentaire minimal et cohérent.

Documents de référence à maintenir :
- PRP,
- PRD,
- ADR / registre de décisions,
- documents techniques dédiés si nécessaire,
- documents data dédiés si nécessaire,
- documents UX/UI dédiés si nécessaire,
- backlog.

Le corpus doit rester proportionné au besoin réel et s’enrichir uniquement lorsque cela devient utile.

---

## 11. Conclusion

Le projet a une ambition forte : construire un produit de conseil sportif personnalisé, crédible, explicable et engageant.

Le PRP fixe ici la direction générale et les invariants de travail. Toutes les décisions futures doivent rester cohérentes avec ce cadre.

