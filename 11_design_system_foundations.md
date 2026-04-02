# Design System Foundations

## 1. Objet du document

Ce document définit les fondations du design system du produit.

Il a pour rôle de transformer les principes UX/UI, la direction visuelle et les besoins produit en un système graphique et interactionnel cohérent, réutilisable et exploitable.

Il sert de base pour :
- la construction des maquettes,
- la formalisation des tokens,
- la création des composants,
- l’implémentation Flutter,
- la cohérence future du produit.

Il ne constitue pas encore une bibliothèque exhaustive de composants ni une documentation finale de handoff. Il définit le socle.

---

## 2. Intention générale du système

Le design system doit permettre de produire une interface :
- premium,
- sobre,
- lisible,
- cohérente,
- mobile-first,
- crédible,
- scalable.

Le système ne doit pas être purement décoratif. Il doit servir la clarté, la qualité perçue, la vitesse de conception et la robustesse du produit.

---

## 3. Principes de système

### 3.1 Cohérence avant variété
Le système doit réduire l’arbitraire visuel. Les différences entre écrans doivent être justifiées par le besoin, pas par l’improvisation.

### 3.2 Lisibilité avant effet
La hiérarchie de lecture, le contraste et la compréhension priment sur les artifices visuels.

### 3.3 Premium sobre
La sophistication doit venir de la précision d’exécution, pas d’une accumulation d’effets.

### 3.4 Réutilisabilité
Les éléments récurrents doivent être pensés comme des patterns et non comme des exceptions écran par écran.

### 3.5 Compatibilité design-build
Les choix graphiques doivent pouvoir être implémentés proprement dans Flutter sans générer une complexité disproportionnée.

### 3.6 Système orienté produit métier
Le design system doit couvrir non seulement des composants génériques, mais aussi des composants métier liés aux matchs, picks, tickets, contexte et insights.

---

## 4. Architecture générale du système

Le design system pourra être structuré autour des couches suivantes :
- fondations,
- tokens,
- styles globaux,
- composants de base,
- composants composés,
- composants métier,
- patterns d’écran,
- règles d’interaction,
- règles d’usage.

---

## 5. Fondations visuelles

## 5.1 Thème principal
Le produit adopte comme hypothèse de travail un thème principal sombre, premium et structuré.

### Intention
- fond profond,
- surfaces différenciées,
- accent mesuré,
- état colorés lisibles,
- hiérarchie forte.

### Conséquence
Le design system devra être capable de gérer plusieurs niveaux de fond et de surfaces sans perdre en lisibilité.

## 5.2 Palette de rôles
La couleur devra être pensée par rôle, non par intuition ponctuelle.

Rôles attendus :
- background primary,
- background secondary,
- background elevated,
- surface primary,
- surface secondary,
- border subtle,
- border active,
- text primary,
- text secondary,
- text tertiary,
- accent primary,
- accent dim,
- success,
- success dim,
- error,
- error dim,
- warning ou attention si nécessaire,
- info si nécessaire.

## 5.3 Contraste
Le contraste devra être suffisant pour :
- lecture confortable,
- hiérarchie claire,
- visibilité des CTA,
- lisibilité des états.

La sophistication visuelle ne doit jamais se faire au détriment de la lecture.

---

## 6. Typographie

## 6.1 Rôle stratégique de la typographie
La typographie est un pilier du produit. Elle contribue fortement à la perception premium, à la crédibilité et à la lisibilité mobile.

## 6.2 Orientation typographique actuelle
La direction retenue à ce stade est inspirée d’une esthétique system-first premium proche de l’environnement Apple, tout en restant ouverte quant au choix final cross-platform.

Le choix final de police n’est pas encore définitivement acté.

## 6.3 Hiérarchie attendue
Le système typographique devra au minimum couvrir :
- display / hero,
- title large,
- title medium,
- section title,
- body,
- body secondary,
- label,
- caption,
- numerical emphasis,
- microcopy.

## 6.4 Usage des chiffres
Le produit manipulant beaucoup de cotes, valeurs, scores, indicateurs et statistiques, les chiffres devront bénéficier :
- d’une excellente lisibilité,
- d’une hiérarchie spécifique,
- d’une cohérence forte sur toutes les vues métier.

## 6.5 Tension visuelle
La typographie devra donner une sensation de précision, d’élégance et de stabilité, sans rigidité excessive.

---

## 7. Espacements et rythme

## 7.1 Système de spacing
Un système de spacing cohérent devra être défini afin de garantir :
- l’alignement,
- la respiration visuelle,
- la répétabilité des compositions,
- la densité maîtrisée des écrans mobiles.

## 7.2 Intention
Le produit doit trouver le bon équilibre entre :
- confort,
- densité d’information,
- sensation premium,
- rapidité de scan.

Le spacing ne doit être ni trop compact, ni trop aéré au point de diluer l’information.

---

## 8. Rayons, formes et géométrie

## 8.1 Arrondis
Le produit doit s’appuyer sur des arrondis confortables et premium, déjà cohérents avec la direction visuelle de référence.

## 8.2 Intention géométrique
Les formes doivent inspirer :
- modernité,
- douceur maîtrisée,
- densité maîtrisée,
- cohérence mobile.

## 8.3 Niveaux de rayon
Le système devra distinguer plusieurs niveaux :
- petit rayon,
- rayon standard,
- rayon de carte,
- rayon fort pour composants ou sheets si nécessaire.

---

## 9. Surfaces, bordures et élévation

## 9.1 Surfaces
Les surfaces doivent permettre de différencier clairement :
- le fond principal,
- les cartes,
- les zones interactives,
- les zones de focus,
- les overlays ou sheets.

## 9.2 Bordures
Les bordures devront rester fines, discrètes et utiles à la structure.

## 9.3 Ombres et élévation
Les ombres doivent être :
- sobres,
- cohérentes,
- utilisées avec discipline,
- pensées pour renforcer la profondeur sans bruit visuel.

Le système ne doit pas reposer uniquement sur les ombres pour distinguer les surfaces.

---

## 10. Iconographie

## 10.1 Intention
L’iconographie doit être simple, claire, moderne et cohérente avec le ton premium du produit.

## 10.2 Rôle
Les icônes doivent aider à :
- la navigation,
- la compréhension rapide,
- la signalétique des états,
- la lisibilité des composants.

## 10.3 Risques à éviter
- style d’icônes trop ludique,
- mélange de familles visuelles,
- icônes décoratives sans utilité.

---

## 11. Mouvement et feedback

## 11.1 Rôle du mouvement
Le mouvement doit clarifier, confirmer et relier les états du produit.

## 11.2 Cas d’usage
Le système d’interaction devra couvrir :
- transitions d’écran,
- ouverture de détails,
- sélection de pick,
- validation,
- chargement,
- états d’erreur,
- changements d’état du ticket.

## 11.3 Niveau d’intensité
Les animations doivent rester subtiles, rapides et précises.

---

## 12. États transverses du système

Le design system devra définir des règles pour les états suivants :
- default,
- hover si pertinent sur certaines plateformes,
- pressed,
- focused si pertinent,
- selected,
- active,
- disabled,
- loading,
- success,
- warning,
- error,
- empty.

Ces états doivent être cohérents entre composants.

---

## 13. Composants de base à couvrir

Le système devra au minimum couvrir :
- boutons,
- champs de saisie,
- sélecteurs,
- chips,
- tabs,
- cartes,
- badges,
- tags,
- icônes,
- listes,
- cellules de navigation,
- modals / sheets,
- toasts,
- loaders,
- empty states,
- feedback messages.

---

## 14. Composants métier à couvrir

Le produit nécessitera également des composants métier spécifiques, par exemple :
- carte match,
- carte pick,
- carte combiné,
- résumé de ticket,
- ligne de pick sélectionné,
- bloc de justification,
- bloc de contexte,
- indicateur de confiance,
- indicateur de risque,
- résumé de performance,
- carte d’insight,
- module de recommandation.

Ces composants devront être traités comme des briques système, pas comme des exceptions locales.

---

## 15. Patterns de mise en page à anticiper

Le produit devra probablement réutiliser plusieurs patterns récurrents :
- écran à header + contenu scrollable,
- liste de cartes,
- détail structuré en sections,
- écran avec CTA sticky ou barre d’action,
- feuille modale,
- dashboard modulaire,
- zone de filtre horizontale,
- bloc d’explication ou de contexte expandable si retenu.

Ces patterns devront être documentés ensuite.

---

## 16. Gouvernance du design system

Le design system devra être gouverné avec discipline.

Principes :
- tout nouveau composant doit être justifié,
- éviter les doublons visuels ou fonctionnels,
- privilégier l’évolution des composants existants,
- documenter les usages,
- maintenir un lien clair entre design et build.

---

## 17. Lien avec Flutter

Le design system devra être pensé de manière à pouvoir être traduit proprement dans une architecture Flutter.

Cela implique :
- des tokens clairs,
- des styles réutilisables,
- des composants récurrents bien identifiés,
- une hiérarchie système compatible avec l’implémentation,
- une attention particulière aux états et aux variantes.

Le design system doit aider le build, pas le ralentir.

---

## 18. Livrables à produire ensuite

À partir de ces fondations, les sous-livrables suivants devront être créés :
- color system,
- typography scale,
- spacing scale,
- radii and elevation rules,
- component inventory,
- component specifications,
- pattern library,
- design-build mapping.

---

## 19. Risques à éviter

- système trop vague pour être utile,
- système trop complexe pour le MVP,
- style premium qui dégrade la lisibilité,
- composants dessinés sans logique de réutilisation,
- écart trop fort entre design system et implémentation Flutter,
- absence de gouvernance sur les composants.

---

## 20. Conclusion

Le design system est un levier de cohérence, de qualité perçue et de vitesse d’exécution.

Ce document pose ses fondations en cohérence avec la vision produit, l’ambition UX/UI et la direction visuelle retenue. Il constitue la base de travail pour la structuration des tokens, composants et futures maquettes du produit.

