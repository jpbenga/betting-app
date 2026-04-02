# Screen Specifications

## 1. Objet du document

Ce document décrit les spécifications fonctionnelles et UX de chaque écran clé du produit.

Il sert à préparer le maquettage détaillé, puis le handoff vers le build. Il doit permettre de clarifier, écran par écran :
- l’objectif,
- le contenu,
- les composants,
- les actions,
- les états,
- les dépendances,
- les points de vigilance.

Il ne remplace ni le PRD, ni les user flows, ni le design system. Il applique ces cadres à des écrans concrets.

---

## 2. Structure standard d’une screen spec

Chaque écran doit être documenté avec les rubriques suivantes :
- nom de l’écran,
- objectif,
- utilisateurs concernés,
- préconditions,
- contenu principal,
- composants attendus,
- actions utilisateur,
- données nécessaires,
- états à prévoir,
- règles métier visibles,
- transitions et navigation,
- points de vigilance UX/UI,
- dépendances.

---

## 3. Écrans à couvrir dans le périmètre initial

Le périmètre initial couvre les écrans suivants :
- Splash,
- Connexion,
- Inscription,
- Onboarding Welcome,
- Onboarding Marchés préférés,
- Onboarding Style de pari,
- Onboarding Niveau de risque,
- Onboarding Cote cible et nombre de sélections,
- Onboarding Résumé du profil,
- Home,
- Liste des matchs,
- Détail match,
- Combiné,
- Ticket,
- Historique,
- Détail d’un ticket historique,
- Insights / Performance,
- Profil,
- Préférences,
- Notifications / états système si nécessaires.

---

## 4. Spécifications des écrans

## 4.1 Splash

### Objectif
Assurer une entrée propre dans l’application et gérer la redirection initiale selon l’état utilisateur.

### Utilisateurs concernés
Tous les utilisateurs.

### Préconditions
Aucune.

### Contenu principal
- identité de marque,
- éventuel état de chargement,
- vérification de session.

### Composants attendus
- logo ou marque,
- indicateur de chargement discret.

### Actions utilisateur
Aucune action principale attendue.

### Données nécessaires
- état de session,
- statut onboarding.

### États à prévoir
- chargement,
- session valide,
- utilisateur non connecté,
- erreur de chargement critique.

### Règles métier visibles
L’écran doit rediriger vers le bon parcours sans créer de friction inutile.

### Transitions et navigation
- vers connexion,
- vers onboarding,
- vers home.

### Points de vigilance UX/UI
L’écran doit rester très bref et premium.

### Dépendances
- authentification,
- persistance session.

---

## 4.2 Connexion

### Objectif
Permettre à un utilisateur existant d’accéder à son compte.

### Contenu principal
- champs d’identification,
- CTA de connexion,
- accès à l’inscription,
- récupération d’accès si retenue.

### Composants attendus
- champs de formulaire,
- bouton principal,
- liens secondaires,
- feedback d’erreur.

### Actions utilisateur
- saisir ses informations,
- se connecter,
- aller vers inscription.

### Données nécessaires
- identifiants utilisateur.

### États à prévoir
- vide,
- saisie invalide,
- chargement,
- erreur,
- succès.

### Règles métier visibles
Les messages d’erreur doivent être clairs et non anxiogènes.

### Transitions et navigation
- vers home,
- vers onboarding si compte incomplet,
- vers inscription.

### Points de vigilance UX/UI
Simplicité, clarté, pas de friction inutile.

---

## 4.3 Inscription

### Objectif
Permettre la création d’un nouveau compte.

### Contenu principal
- champs d’inscription,
- validation,
- accès à la connexion.

### Actions utilisateur
- créer un compte,
- aller vers connexion.

### États à prévoir
- vide,
- saisie invalide,
- chargement,
- succès,
- erreur.

### Transitions et navigation
- vers onboarding,
- vers connexion.

### Points de vigilance UX/UI
Le formulaire doit rester léger et rassurant.

---

## 4.4 Onboarding Welcome

### Objectif
Introduire la promesse du produit et préparer l’onboarding.

### Contenu principal
- proposition de valeur,
- explication brève du bénéfice,
- CTA pour commencer.

### Composants attendus
- headline,
- texte court,
- bouton principal.

### Actions utilisateur
- démarrer l’onboarding.

### États à prévoir
- nominal uniquement.

### Points de vigilance UX/UI
Créer un sentiment de qualité et de clarté, sans excès marketing.

---

## 4.5 Onboarding Marchés préférés

### Objectif
Identifier les marchés que l’utilisateur préfère consulter et jouer.

### Contenu principal
- sélection de marchés,
- explication de l’utilité de cette étape.

### Composants attendus
- liste ou chips de sélection,
- CTA de progression,
- éventuel helper text.

### Actions utilisateur
- sélectionner un ou plusieurs marchés,
- continuer.

### Données nécessaires
- liste de marchés disponibles au MVP.

### États à prévoir
- aucune sélection,
- sélection simple,
- sélection multiple.

### Règles métier visibles
Un minimum ou une validation de sélection peut être requis selon arbitrage futur.

### Points de vigilance UX/UI
L’étape doit être simple, pédagogique et rapide.

---

## 4.6 Onboarding Style de pari

### Objectif
Comprendre si l’utilisateur privilégie plutôt les simples, les combinés, ou une approche mixte.

### Contenu principal
- options de style,
- explication synthétique.

### Actions utilisateur
- choisir un style,
- continuer.

### États à prévoir
- aucune sélection,
- style sélectionné.

---

## 4.7 Onboarding Niveau de risque

### Objectif
Définir la tolérance au risque initiale de l’utilisateur.

### Contenu principal
- choix entre profils type prudent, équilibré, agressif,
- explication brève des implications.

### Actions utilisateur
- sélectionner un niveau,
- continuer.

### États à prévoir
- aucune sélection,
- niveau sélectionné.

### Points de vigilance UX/UI
La présentation ne doit pas inciter artificiellement aux profils plus risqués.

---

## 4.8 Onboarding Cote cible et nombre de sélections

### Objectif
Recueillir des préférences complémentaires pour personnaliser les futurs combinés.

### Contenu principal
- plage de cote cible,
- nombre de sélections souhaité.

### Composants attendus
- contrôles de sélection simples,
- feedback clair sur le choix courant.

### Actions utilisateur
- définir les préférences,
- continuer.

### États à prévoir
- valeurs non définies,
- valeurs définies.

---

## 4.9 Onboarding Résumé du profil

### Objectif
Restituer le profil initial construit à partir des réponses.

### Contenu principal
- résumé des choix,
- explication de l’impact sur la personnalisation,
- CTA de confirmation.

### Actions utilisateur
- confirmer,
- revenir modifier si cette option est retenue.

### Points de vigilance UX/UI
L’utilisateur doit sentir que ses choix auront une utilité réelle.

---

## 4.10 Home

### Objectif
Offrir une porte d’entrée personnalisée vers les matchs, picks, combinés et tickets.

### Contenu principal
- résumé personnalisé,
- matchs ou picks mis en avant,
- accès rapide au combiné en cours,
- accès au ticket en cours si pertinent,
- accès éventuel aux insights.

### Composants attendus
- header personnalisé,
- cartes de matchs ou de picks,
- modules contextuels,
- CTA de reprise.

### Actions utilisateur
- entrer dans un match,
- ouvrir le combiné,
- consulter un ticket,
- naviguer vers les autres zones.

### Données nécessaires
- préférences utilisateur,
- matchs à venir,
- recommandations,
- état éventuel du combiné ou ticket en cours.

### États à prévoir
- première visite,
- home personnalisée standard,
- aucun match disponible,
- aucune recommandation,
- erreur partielle de chargement.

### Règles métier visibles
La home doit refléter la personnalisation sans devenir un tableau de bord confus.

### Points de vigilance UX/UI
C’est un écran stratégique de rétention.

---

## 4.11 Liste des matchs

### Objectif
Permettre d’explorer les matchs de Ligue 1 à venir.

### Contenu principal
- liste ou regroupement de matchs,
- filtres,
- tri,
- état des marchés disponibles.

### Composants attendus
- cartes match,
- contrôles de filtre,
- recherche éventuelle si retenue plus tard.

### Actions utilisateur
- consulter un match,
- filtrer,
- trier.

### États à prévoir
- liste chargée,
- chargement,
- vide,
- erreur.

### Points de vigilance UX/UI
Lecture rapide et hiérarchie claire.

---

## 4.12 Détail match

### Objectif
Présenter un match, ses marchés, ses recommandations et son contexte.

### Contenu principal
- informations générales du match,
- marchés disponibles,
- cotes,
- éléments de contexte,
- picks recommandés,
- explications,
- actions d’ajout à la sélection.

### Composants attendus
- header match,
- sections de marchés,
- cartes pick,
- blocs de justification,
- blocs de contexte.

### Actions utilisateur
- consulter les marchés,
- lire les explications,
- ajouter un pick,
- accéder au combiné.

### Données nécessaires
- données match,
- marchés,
- cotes,
- signaux de contexte,
- recommandations.

### États à prévoir
- chargement,
- pas de recommandation,
- contexte partiel,
- erreur partielle ou complète.

### Règles métier visibles
Un pick affiché doit être lié à une logique explicable.

### Points de vigilance UX/UI
Éviter la surcharge tout en gardant richesse et crédibilité.

---

## 4.13 Combiné

### Objectif
Permettre à l’utilisateur de construire et ajuster sa sélection.

### Contenu principal
- picks sélectionnés,
- cote totale,
- options d’ajout ou de retrait,
- paramètres éventuels de personnalisation,
- CTA de validation.

### Composants attendus
- liste de picks,
- résumé de cote,
- contrôles d’édition,
- CTA principal.

### Actions utilisateur
- retirer un pick,
- ajouter un pick,
- ajuster sa sélection,
- valider le ticket.

### Données nécessaires
- picks choisis,
- cotes,
- éventuelles préférences liées au combiné.

### États à prévoir
- combiné vide,
- combiné avec un pick,
- combiné avec plusieurs picks,
- erreur de recalcul,
- données de cote non disponibles.

### Règles métier visibles
La cote doit être recalculée à chaque modification.

### Points de vigilance UX/UI
Le contrôle utilisateur doit être très fort sur cet écran central.

---

## 4.14 Ticket

### Objectif
Permettre le suivi d’une sélection validée.

### Contenu principal
- résumé du ticket,
- statut global,
- statut par pick,
- progression,
- résultat final si disponible.

### Actions utilisateur
- consulter l’état du ticket,
- revenir plus tard,
- basculer vers historique si terminé.

### États à prévoir
- ticket en attente,
- ticket en cours,
- ticket terminé,
- ticket perdu/gagné selon logique de suivi retenue,
- données live indisponibles.

### Points de vigilance UX/UI
L’écran doit encourager le retour et rendre la progression lisible.

---

## 4.15 Historique

### Objectif
Permettre à l’utilisateur de retrouver ses tickets passés.

### Contenu principal
- liste de tickets,
- filtres éventuels,
- accès au détail.

### Actions utilisateur
- consulter un ancien ticket,
- filtrer ou trier si nécessaire.

### États à prévoir
- historique vide,
- historique chargé,
- erreur de chargement.

### Points de vigilance UX/UI
L’écran doit donner une sensation de mémoire produit utile, pas de simple archive brute.

---

## 4.16 Détail d’un ticket historique

### Objectif
Permettre l’analyse rétrospective d’un ticket passé.

### Contenu principal
- composition finale,
- résultat par pick,
- résultat global,
- éléments de lecture utiles.

### Actions utilisateur
- revoir le ticket,
- naviguer vers insights si pertinent.

### États à prévoir
- données complètes,
- données partielles,
- erreur.

---

## 4.17 Insights / Performance

### Objectif
Rendre visible la promesse de personnalisation et d’apprentissage.

### Contenu principal
- marchés les plus joués,
- marchés les plus performants,
- tendances de comportement,
- feedbacks personnalisés,
- recommandations de réglage éventuelles.

### Composants attendus
- cartes d’insights,
- graphiques ou visualisations si retenus plus tard,
- messages interprétatifs.

### Actions utilisateur
- explorer ses tendances,
- comprendre les recommandations,
- éventuellement modifier ses préférences.

### Données nécessaires
- historique utilisateur,
- agrégats de performance,
- signaux comportementaux.

### États à prévoir
- pas assez de données,
- insights disponibles,
- erreur de chargement.

### Points de vigilance UX/UI
L’écran doit être utile, lisible et non culpabilisant.

---

## 4.18 Profil

### Objectif
Permettre à l’utilisateur de consulter et gérer les informations de son compte.

### Contenu principal
- résumé profil,
- accès aux préférences,
- paramètres compte.

### Actions utilisateur
- ouvrir préférences,
- gérer son compte,
- consulter réglages.

### États à prévoir
- nominal,
- erreur de chargement partielle.

---

## 4.19 Préférences

### Objectif
Permettre à l’utilisateur d’ajuster son profil de personnalisation.

### Contenu principal
- marchés favoris,
- style de pari,
- niveau de risque,
- paramètres pertinents retenus au MVP.

### Actions utilisateur
- modifier ses préférences,
- sauvegarder.

### États à prévoir
- modification en cours,
- sauvegarde réussie,
- erreur de sauvegarde.

### Règles métier visibles
Les changements de préférences doivent influencer les recommandations futures.

---

## 4.20 Notifications / états système

### Objectif
Informer l’utilisateur d’un événement utile ou d’un état important du produit.

### Contenu principal
- messages liés au ticket,
- mises à jour utiles,
- événements importants.

### Points de vigilance UX/UI
Les notifications doivent soutenir la valeur d’usage, pas créer du bruit.

---

## 5. Écrans ou zones à détailler plus tard

Les éléments suivants pourront nécessiter des specs dédiées plus fines :
- filtres avancés,
- composants de visualisation de performance,
- vues de notifications plus détaillées,
- gestion d’erreurs transverse,
- paramètres complémentaires non retenus au MVP.

---

## 6. Conclusion

Ce document pose une première couche de screen specs pour l’ensemble des écrans cœur du produit.

Il devra être affiné à mesure que les flows, composants métier et maquettes progresseront, mais il fournit déjà la structure nécessaire pour engager un chantier de design détaillé et un futur handoff vers le build.

