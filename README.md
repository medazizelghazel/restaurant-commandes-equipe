# restaurant-commandes

Application console de gestion des commandes d'un restaurant : carte et menus composés,
commande par table, calcul de l'addition selon une politique de tarif, suivi du cycle de vie
de la commande jusqu'au paiement.

Projet d'examen — POO Avancée & Design Patterns, IT Business School, 1re année Cycle Ingénieur.
Auteur : Mohamed Aziz Elghazel & Mohamed Gara Hilel

## Périmètre (v1)

1. Gérer la carte : plats et menus composables.
2. Prendre une commande pour une table.
3. Calculer l'addition (tarif normal, happy hour, fidélité) et payer.
4. Suivre la commande : créée, en préparation, servie, payée, annulée, avec notification.

## Prérequis

- JDK 25
- Maven 3.9+
- JUnit 5 (téléchargé automatiquement par Maven)

## Fiches des patterns

### 1. Composite — `ElementCarte`, `Plat`, `Menu` (structurel)

- **Ce que j'ai fait** : `Plat` (feuille) et `Menu` (composite) implémentent `ElementCarte`.
  Un menu peut contenir des plats ou d'autres menus, et `prix()` se calcule récursivement.
- **Pourquoi** : le restaurant propose des formules composées. Le client appelle `prix()`
  de la même façon pour un plat ou un menu, sans `instanceof`.
- **Ce que ça coûte** : une interface et une hiérarchie en plus ; les prix sont des `double`
  (suffisant ici, `BigDecimal` serait plus rigoureux pour de l'argent).

### 2. Strategy — `PolitiqueTarif` (comportemental)

- **Ce que j'ai fait** : `TarifNormal`, `TarifHappyHour` (-20 % de 17h à 19h) et
  `TarifFidelite` (-10 %) implémentent `PolitiqueTarif`.
- **Pourquoi** : les règles de prix changent souvent. Une nouvelle règle est une nouvelle
  classe, sans modifier l'existant (principe ouvert/fermé).
- **Ce que ça coûte** : plusieurs petites classes pour des règles simples.

### 3. Builder — `Commande.Builder` (créationnel)

- **Ce que j'ai fait** : `Commande` a un constructeur privé et ne se crée que par
  `Commande.Builder`. La validation (table > 0, au moins un article) est dans `build()`,
  et la liste d'articles livrée est immuable.
- **Pourquoi** : aucune commande invalide ou à moitié construite ne peut exister.
- **Ce que ça coûte** : une classe interne et du code en plus par rapport à un simple
  constructeur.

  
### 4. State — `EtatCommande` (comportemental)

- **Ce que j'ai fait** : cinq états (`Creee`, `EnPreparation`, `Servie`, `Payee`, `Annulee`).
  `Commande` délègue `preparer`, `servir`, `payer` et `annuler` à l'état courant. Par défaut
  toute action est refusée, et chaque état ne redéfinit que ce qu'il autorise.
- **Pourquoi** : supprimer les `if` sur le statut et rendre les transitions illégales
  (payer une commande annulée, annuler une commande servie) impossibles par construction.
- **Ce que ça coûte** : cinq classes pour un petit cycle de vie ; justifié par des règles de
  transition qui pourront grandir.

## Principes SOLID

- **DIP** : le service dépend d'interfaces injectées par constructeur.
- **OCP** : nouvelle règle de prix = nouvelle classe `PolitiqueTarif`.
- **SRP** : le calcul des prix, le cycle de vie, la notification et l'orchestration sont dans
  des classes séparées.
- **Entorse assumée** : `Commande.changerEtat` est visible dans tout le package (pas privé)
  pour que les états puissent changer l'état courant.

  


  
## Compiler, lancer, tester

```bash
mvn compile
mvn test
java -cp target/classes restaurant.Main            # tarif normal
java -cp target/classes restaurant.Main happy      # happy hour
java -cp target/classes restaurant.Main fidelite   # fidélité
```

## Architecture

- **`Main`** : seul endroit qui fait les `new` des implémentations ; il choisit la politique
  de tarif et injecte les dépendances par constructeur.
- **`CommandeService`** : cœur métier, il ne connaît que des interfaces
  (`PolitiqueTarif`, `Notificateur`) et une horloge injectée.
- **Tests** : des doublures en lambda, sans vraie console ni vraie horloge.


### Diagrammes

![Diagramme de classes](docs/uml.png)

![Cas d'usage](docs/usecases.png)

![Cycle de vie d'une commande](docs/etats.png)

![Séquence du paiement](docs/sequence-paiement.png)

Sources PlantUML : dossier `docs/`.