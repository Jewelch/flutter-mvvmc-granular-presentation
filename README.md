# Présentation scalable en Flutter : Clean Architecture, MVVM-C et ViewModels granulaires

Ce dépôt documente une **vision d’architecture** pour Flutter : séparer clairement *où* vit la structure globale (Clean Architecture) et *comment* est organisée la couche présentation, sans confondre les niveaux ni s’enfermer dans un seul ViewModel géant par écran.

Les captures dans `docs/images/` illustrent concrètement ces idées dans des projets réels (structure de fichiers, code d’écran, ViewModel, accès aux dépendances, états UI).

---

## Arrêter de mélanger les niveaux architecturaux

Comparer **MVC, MVVM, MVP** et **Clean Architecture** comme s’ils s’opposaient est trompeur : **ils ne sont pas sur le même plan**.

| Niveau | Rôle |
|--------|------|
| **Clean Architecture** | Architecture *système* ou *feature* (domaine, cas d’usage, données, règles). |
| **MVC / MVVM / MVP** | Patterns de la **couche présentation** (comment l’UI parle à la logique d’affichage). |

**Modèle mental correct :** une app “Clean” **inclut** nécessairement un choix (ou une combinaison) de pattern de présentation.

---

## Le vrai problème à l’échelle

MVC, MVVM ou MVP **cassent souvent à l’échelle**, pas le premier jour, mais inévitablement :

- ViewModels / Contrôleurs / Presenters **gonflent**
- Les responsabilités **fuient** entre fichiers
- On compense par des extensions, des splits artificiels, des rustines

Ce n’est pas qu’un problème de “mauvais dev” : c’est une **limite du pattern** quand un seul objet porte tout l’écran.

---

## Approche plus scalable (centrée Flutter)

Plutôt qu’un ViewModel monolithique par écran :

1. **Découper par responsabilité** (un sous-widget = un périmètre clair).
2. **Orchestrer au niveau écran** via un **Coordinator**.

C’est une variation de **MVVM-C** : **Coordinator + ViewModels granulaires**.

Les images ci-dessous montrent exactement cette décomposition (module `demo`, widgets `address_suggestions`, `user`, `token`, `product`, etc.) et les mécanismes qui l’accompagnent.

---

## Galerie : ce que montrent les images

### 1. Composition d’écran et Coordinator (`DemoScreen`)

![DemoScreen : SmartScaffold, slivers, sous-vues, refresh délégué au Coordinator](docs/images/01-demo-screen-mvvmc-composition.png)

L’écran étend une base liée au **Coordinator** (`DemoScreen` / `DemoCoordinator`). Le `build` **compose** l’UI avec des sous-vues (`SliverAppbarView`, `AddressSuggestionsView`, `UserView`, `TokenView`, `ProductDetailsView`, etc.). Les actions transverses (ex. **pull-to-refresh** via `coordinator.onRefresh`, **FAB** de navigation) passent par le **Coordinator**, pas par une accumulation de logique dans un seul widget.

**À retenir :** l’écran = **composition UI** ; le Coordinator = **orchestration du flux** de cet écran.

---

### 2. ViewModel granulaire et module fichier (`address_suggestions`)

![Structure demo/widgets (triplets m / v / vm) et AddressSuggestionsViewModel](docs/images/02-address-suggestions-viewmodel.png)

L’arborescence montre le découpage **un sous-domaine UI = un dossier** avec `*_m.dart`, `*_v.dart`, `*_vm.dart` (ex. `address_suggestions`, `product`, `token`, `user`). Le fichier ouvert illustre un **ViewModel focalisé** : règles courtes (ex. longueur minimale avant appel), appel au **model** pour les suggestions, état local (`ObservableValue`) pour la suggestion sélectionnée.

**À retenir :** granularité **fichier + responsabilité**, pas un “god ViewModel”.

---

### 3. Accès aux dépendances : `InheritedWidget` et extensions sur `BuildContext`

![inheritance_provider : findCoordinator / findViewModel sur le contexte](docs/images/03-inheritance-provider-context.png)

Plutôt que de tout passer par un seul mécanisme global, le projet expose des **extensions** sur `BuildContext` pour retrouver le **Coordinator** ou un **ViewModel** via des `InheritedWidget` dédiés (`findCoordinator<T>()`, `findViewModel<VM>()`), avec garde-fous (logs si oubli dans l’arbre). La structure `shared/bases/` (`base_coordinator`, `base_screen`, `base_view_model`, `view_modeled_widget`) matérialise les contrats communs.

**Équivalent conceptuel** aux ergonomies type `coordinatorOf(context)` / `viewModelOf<T>(context)` ou `ref.read(...)` sous Riverpod : **point d’accès explicite** depuis l’UI ou la logique de présentation.

---

### 4. Clean Architecture + présentation : BLoC et pattern matching sur l’état

![Module products : domain + presentation/bloc + switch sur l’état](docs/images/04-clean-arch-bloc-pattern-matching.png)

Cette capture vient d’un autre projet (`mastering_tests`) mais **resserre le même principe** : couches **domain** (entities, repository, use cases) séparées de **presentation** (ici **BLoC** au lieu de ViewModel). L’écran enchaîne un **`switch (state)`** sur des états explicites (`Idle`, `Loading`, `Error`, `Empty`, `Success`).

**À retenir :** le **backbone Clean** reste ; le pattern de présentation peut être **MVVM granulaire + Coordinator** *ou* **BLoC** (ou autre), tant que les **frontières** et le **flux de données** restent clairs.

---

### 5. Vue branchée sur Coordinator + ViewModel et états “quadruples”

![ProductDetailsView : ViewModeledWidget + when(loading, noData, error, data)](docs/images/05-product-view-quadruple-state.png)

`ProductDetailsView` étend un widget de base du type **`ViewModeledWidget<DemoCoordinator, ProductViewModel>`** : lien explicite vers le **Coordinator d’écran** et le **ViewModel** du sous-composant. Le rendu utilise un **`.when(...)`** (loading / noData / error / data), typique d’un modèle d’état algébrique (souvent avec `freezed` ou équivalent).

**À retenir :** la **vue** reste déclarative ; les **transitions d’état** sont **nommées et exhaustives**, ce qui scale mieux que des booléens épars.

---

## Règles de communication (flux propre)

Ordre strict recommandé :

1. **View → ViewModel** (état et intentions locales du sous-widget).
2. **ViewModel → Coordinator** (besoin de coordination, navigation, agrégation, appels use case).
3. **Coordinator → UseCase** (règles métier).

**Les ViewModels ne dialoguent pas directement entre eux.** Si une brique a besoin d’une autre, ça transite par le **Coordinator** (source unique d’orchestration pour l’écran).

Le Coordinator porte le **flux** ; il ne devrait pas devenir un **god object métier** — le domaine reste dans les **use cases** et le **repository**.

---

## Pourquoi cette approche tient mieux

- Pas de ViewModels “fourre-tout”.
- Frontières nettes entre sous-vues.
- Flux de données **prévisible**.
- Alignement naturel avec la **composition de widgets** Flutter.
- Croissance de complexité **sans explosion** d’un seul fichier.

---

## Synthèse

- **Clean Architecture** : ossature (feature / système).
- **MVC / MVVM / MVP** : valables comme **patterns de présentation**, pas comme substitut à la structure globale.
- **Évolution pratique à l’échelle :** **ViewModels granulaires + Coordinator** pour l’orchestration d’écran, avec des états UI **explicites** (switch / when) et un accès aux dépendances **clair** (Inherited / Provider / Riverpod, selon le projet).

---

## Licence

Contenu de documentation : précisez la licence souhaitée lorsque le dépôt sera public (ex. CC BY 4.0 ou MIT pour du texte + images si vous en êtes l’auteur).
