# 📂 DOCUMENTATION TECHNIQUE : ARCHITECTURE DES INTERACTIONS (V1.0)
# PROJET : AI SPORTS ASSISTANT - PREMIUM PROTOTYPE

Ce document définit les comportements dynamiques, les transitions et les états de composants pour l'intégralité du prototype dans Google Stitch.

---

## 🟦 PHASE 1 : ACCÈS & IDENTITÉ (SCREENS 4.1 - 4.4)

### 4.1 | Splash Screen
* **Composants :** Logo (P0), Background Primary.
* **Logique :** Timer automatique de 2500ms.
* **Transition :** `Deep Cross-Fade` (800ms) vers 4.2.
* **Animation :** Pulse cyclique sur l'opacité du logo (0.7 <-> 1.0).

### 4.2 & 4.3 | Login & Signup
* **Composants :** Inputs (3.4), Button (3.3).
* **Interactions Inputs :** * Tap -> État `Focused` (Glow accent).
    * Saisie -> État `Filled` (Validation visuelle).
* **Interactions Boutons :** * Clic -> État `Loading` (1.2s) pour simuler l'auth.
    * Erreur -> Animation `Shake` latérale + Message d'erreur rouge.
* **Transition :** `Horizontal Slide (Push)` vers 4.4.

### 4.4 | Onboarding Welcome
* **Composants :** Brand Asset, Headlines, Button (3.3).
* **Séquence d'entrée :** Staggered Reveal (Décalage de 200ms par élément).
* **Interaction :** Clic "Démarrer" -> `Scale Down (97%)` -> `Slide (Push)` vers 4.5.

---

## 🟩 PHASE 2 : LE MOTEUR DE PERSONNALISATION (SCREENS 4.5 - 4.9)

### 4.5 | Marchés Préférés
* **Composants :** Chip Group (3.5).
* **Interaction :** Multi-sélection. Chaque Chip bascule en état `Selected` avec un effet de rebond (Spring).
* **Validation :** Bouton "Continuer" `Disabled` tant que `count < 1`.

### 4.6 & 4.7 | Style & Risque
* **Composants :** Selector (6.1).
* **Interaction :** Single-selection (Radio logic). 
* **Feedback :** Le texte de description (Helper Text) change via un `Fade-cross` selon le profil choisi (Prudent/Aggressif).

### 4.8 | Cotes & Sélections
* **Composants :** Stepper (5.2), Numerical Input (3.4).
* **Interaction Stepper :** Animation `Scale` sur le chiffre à chaque incrément.
* **Typographie :** Utilisation stricte du style `Numerical Emphasis` pour les cotes.

### 4.9 | Résumé du Profil
* **Composants :** Preference Cards (3.17) en mode `Read-only`.
* **Séquence :** Les cartes "volent" dans l'écran une par une (Slide-up successif).
* **Transition finale :** Clic "Découvrir" -> `Loading (800ms)` -> `Shared Axis Zoom` vers 4.10.

---

## 🟧 PHASE 3 : FLUX OPÉRATIONNEL (SCREENS 4.10 - 4.12)

### 4.10 | Home Hub
* **Composants :** Tab Bar (3.1), Pick Cards (3.8), Sticky Combo (3.11).
* **Navigation :** * Tap Pick Card -> `Expand` vers 4.12.
    * Tap Tab "Matchs" -> `Slide` vers 4.11.
* **Scroll :** Sticky Header (3.2) qui se réduit au scroll.

### 4.11 | Liste des Matchs
* **Composants :** Filters (3.5), Match Cards (3.6).
* **Interaction :** Changement de filtre -> `Skeleton Loader` (400ms) sur la liste.
* **Navigation :** Tap Carte -> `Slide (Push)` vers 4.12.

### 4.12 | Détail Match (L'Analyse)
* **Composants :** AI Pick Card (3.8), Justification Block (3.9).
* **Action Clé :** Bouton "Ajouter au combiné".
    * Action -> Animation `Added` (Checkmark).
    * Feedback -> `Fly-to-cart` : une particule visuelle se déplace vers la Combo Card (3.11).
    * Update -> La Combo Card pulse et met à jour la cote totale.

---

## 🟥 PHASE 4 : TRANSACTION & HISTORIQUE (SCREENS 4.13 - 4.19)

### 4.13 | Combiné (Builder)
* **Composants :** Pick Rows (5.5), Stake Input (3.4).
* **Entrée :** `Slide-up` Modal depuis le bas.
* **Interaction :** Swipe sur une ligne pour supprimer -> Recalcul immédiat des gains (Glow sur le chiffre).
* **Validation :** Tap "Placer le pari" -> `Loading (1.5s)` -> Transition vers 4.14.

### 4.14 | Ticket Actif
* **Composants :** Status Badge (5.4).
* **Live :** Animation de pulsation infinie sur le badge "LIVE" (Indicateur temps réel).

### 4.17 | Performance (Insights)
* **Composants :** Chart (6.4), Insight Cards (3.16).
* **Interaction :** Tap sur une barre du graphique -> Tooltip de donnée.
* **Lien :** Bouton "Ajuster mon profil" -> `Slide` direct vers 4.19.

### 4.19 | Édition des Préférences
* **Composants :** Editable Cards (3.17).
* **Interaction :** Mode édition immédiat.
* **Save :** Clic "Sauvegarder" -> `Success Toast` (5.4) -> `Pop` vers 4.18.

---

## 🛠 PARAMÈTRES GLOBAUX DU DESIGN SYSTEM
* **Haptic Feedback :** `Scale(0.97)` sur tous les `Pressed States`.
* **Easing :** Standard Material 3 (Cubic-bezier 0.4, 0, 0.2, 1).
* **Pacing :** 200ms pour les feedbacks, 400ms pour les slides, 600-800ms pour les transitions d'états majeurs.
