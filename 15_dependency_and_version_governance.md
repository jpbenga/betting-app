# Dependency & Version Governance

## 1. Objet du document

Ce document définit la politique de gouvernance des dépendances et des versions du projet.

Il a pour rôle de réduire les risques de compatibilité, de faciliter la reproductibilité du projet, de soutenir le diagnostic des incidents et de fournir une base stable pour un projet développé avec une forte assistance IA.

---

## 2. Intention

Le projet doit éviter les dérives suivantes :
- utilisation implicite des versions les plus récentes,
- dépendances ajoutées sans contrôle,
- incompatibilités croisées difficiles à diagnostiquer,
- instabilité provoquée par des mises à jour opportunistes,
- absence de traçabilité sur les choix de versions.

La gouvernance des versions doit être considérée comme une exigence structurante, pas comme un détail d’implémentation.

---

## 3. Principes directeurs

### 3.1 Pas de version implicite
Aucune dépendance ne doit être introduite sans version explicitement définie.

### 3.2 Stabilité avant nouveauté
Le projet doit privilégier des versions stables, éprouvées et compatibles, plutôt que les versions les plus récentes par défaut.

### 3.3 Mises à jour maîtrisées
Les mises à jour doivent être intentionnelles, tracées, testées et documentées.

### 3.4 Reproductibilité
Deux environnements de travail correctement configurés doivent pouvoir résoudre le même ensemble de dépendances.

### 3.5 Traçabilité
Les dépendances critiques et leurs versions doivent être documentées et historisées.

---

## 4. Politique générale

## 4.1 Flutter
Le projet doit utiliser le **stable channel** de Flutter.

Aucune adoption automatique d’une version plus récente ne doit être faite sans validation explicite.

## 4.2 Versions figées
Les dépendances critiques doivent être utilisées avec des versions explicitement définies.

## 4.3 Lockfiles
Les lockfiles doivent être conservés et commités lorsque cela est pertinent pour garantir la reproductibilité.

## 4.4 Pas de “latest”
Aucune dépendance ou outil ne doit être ajouté sur la base d’une logique “latest” ou équivalente.

---

## 5. Ce qui doit être versionné explicitement

Le projet devra suivre explicitement les versions des éléments suivants, dès qu’ils seront choisis :
- Flutter,
- Dart,
- SDK Android et outillage Android associé,
- cibles iOS pertinentes,
- dépendances Flutter critiques,
- outils de build,
- dépendances backend,
- dépendances data,
- outils CI/CD si leur version a un impact significatif,
- outils de génération ou d’automatisation critiques.

---

## 6. Registre de dépendances

Le projet devra tenir un registre de dépendances pour les briques critiques.

Chaque entrée du registre devra idéalement préciser :
- nom de la dépendance,
- rôle,
- version retenue,
- date d’introduction,
- raison du choix,
- impact éventuel,
- propriétaire technique,
- statut,
- historique des changements si pertinent.

---

## 7. Règles d’introduction d’une dépendance

Une nouvelle dépendance ne doit être introduite que si :
- son besoin est justifié,
- une alternative native ou déjà présente n’est pas suffisante,
- sa compatibilité avec l’écosystème courant est acceptable,
- son niveau de criticité est compris,
- sa version est explicitement choisie,
- son introduction est documentée.

---

## 8. Règles de mise à jour

Une mise à jour de dépendance doit :
- faire l’objet d’un ticket dédié si elle est significative,
- être testée dans un périmètre clair,
- être documentée si elle modifie le comportement ou les compatibilités,
- éviter les upgrades massifs non maîtrisés,
- être traitée séparément des changements fonctionnels quand c’est possible.

---

## 9. Stratégie recommandée pour les mises à jour

### 9.1 Petites mises à jour maîtrisées
Privilégier des mises à jour ciblées et régulières plutôt que des rattrapages massifs tardifs.

### 9.2 Séparation des sujets
Séparer autant que possible :
- mise à jour de dépendance,
- ajout de fonctionnalité,
- refactorisation,
- correction de bug.

### 9.3 Validation systématique
Toute mise à jour importante doit être accompagnée d’une vérification de compatibilité fonctionnelle et technique.

---

## 10. Usage de l’IA et garde-fous

Dans ce projet, l’usage de l’IA impose des garde-fous supplémentaires.

### Exigences spécifiques
- l’IA ne doit pas proposer une version sans justification,
- l’IA ne doit pas choisir par défaut la version la plus récente,
- l’IA doit respecter la politique de versions documentée,
- l’IA doit citer ou reprendre la version officiellement retenue dans les documents du projet,
- toute nouvelle dépendance proposée par l’IA doit être soumise à validation.

---

## 11. Critères de sélection d’une version

Lorsqu’une version doit être choisie, les critères suivants doivent être pris en compte :
- stabilité,
- compatibilité avec l’écosystème courant,
- maturité,
- documentation,
- impact sur les autres dépendances,
- risque de migration futur,
- cohérence avec la politique générale du projet.

---

## 12. Règles de documentation

Chaque décision importante relative à une dépendance ou à une version devra être reflétée dans le bon support :
- ADR si impact structurant,
- registre de dépendances si impact opérationnel,
- documentation technique si impact d’implémentation,
- ticket si changement isolé et localisé.

---

## 13. Incidents et actions correctives

En cas de problème de compatibilité, le projet doit être capable d’identifier rapidement :
- quelle version est en cause,
- quand elle a été introduite,
- pourquoi elle a été choisie,
- quel composant est affecté,
- quelle action corrective est nécessaire.

Cette capacité dépend directement de la qualité de la gouvernance documentaire des dépendances.

---

## 14. Ce qui sera nécessaire ensuite

La politique définie ici devra être complétée plus tard par :
- la liste réelle des dépendances retenues,
- les versions cibles effectives,
- le registre opérationnel des dépendances,
- la stratégie d’upgrade par lot si nécessaire.

---

## 15. Conclusion

La gouvernance des versions et dépendances est un levier majeur de stabilité dans ce projet.

Elle doit limiter les risques créés par les choix automatiques, renforcer la reproductibilité et rendre les actions correctives plus simples lorsqu’un incident de compatibilité survient.

Ce document fixe la discipline générale à respecter avant l’introduction des choix techniques détaillés.

