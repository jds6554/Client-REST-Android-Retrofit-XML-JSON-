# Client REST Android - Retrofit (JSON & XML)

Application Android (`ma.projet.restclient`) permettant de consommer un service REST pour gérer des comptes bancaires avec les opérations CRUD (Create, Read, Update, Delete), en utilisant **Retrofit** pour les appels API et **RecyclerView** pour l'affichage des données.

## Fonctionnalités

- **Affichage des comptes** : Liste des comptes bancaires (`id`, `solde`, `type`, `dateCreation`) via `RecyclerView`.
- **Support multi-format (JSON & XML)** : Basculement dynamique entre le format **JSON** (Gson) et **XML** (SimpleXML).
- **Ajout d'un compte** : Boîte de dialogue via le bouton flottant (`FloatingActionButton`) pour créer un compte (`COURANT` ou `EPARGNE`).
- **Modification d'un compte** : Mise à jour du solde et du type d'un compte existant.
- **Suppression d'un compte** : Suppression avec boîte de dialogue de confirmation.

## Architecture du projet

- `entities/` : `Compte`, `CompteList` (mapping JSON/XML)
- `api/` : `CompteService` (endpoints Retrofit CRUD)
- `config/` : `RetrofitClient` (configuration dynamique Gson / SimpleXML sur `http://10.0.2.2:8082/`)
- `repository/` : `CompteRepository` (couche intermédiaire pour les appels réseau)
- `adapter/` : `CompteAdapter` (adaptateur `RecyclerView` avec actions Modifier / Supprimer)
- `MainActivity.java` : Interface principale et gestion des dialogues

## Prérequis & Configuration

- Android Studio (API 24+ / targetSdk 34)
- Serveur REST local accessible sur le port `8082` (`http://10.0.2.2:8082/banque/comptes` depuis l'émulateur Android)
- Configuration réseau HTTP autorisée pour `10.0.2.2` dans `res/xml/network_security_config.xml`
