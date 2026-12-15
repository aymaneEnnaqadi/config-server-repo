# Configuration Git · Git configuration

[Français](#français) · [English](#english)

[config-server-repo](https://github.com/aymaneEnnaqadi/config-server-repo) → [config-server](https://github.com/aymaneEnnaqadi/config-server) → [microservice-produits](https://github.com/aymaneEnnaqadi/microservice-produits)

## Français

Ce dépôt contient les paramètres du microservice de produits. Le serveur de configuration lit la branche `main`. Le nom du fichier [microservice-produits.properties](microservice-produits.properties) correspond à la valeur de `spring.application.name` du client.

### Modifier le nombre de produits affichés

1. Modifiez `mes-configs.limitDeProduits` et publiez la modification sur `main`.
2. Vérifiez la valeur dans `propertySources` sur le [serveur de configuration](http://localhost:9101/microservice-produits/default).
3. Pour le TP 2.1, redémarrez le microservice puis consultez [la liste des produits](http://localhost:9001/Produits).

La limite agit sur la réponse HTTP. Les six produits restent dans la base H2. Ce dépôt est public. Gardez les secrets et les identifiants privés hors du dépôt.

## English

This repository stores settings for the product service. Config Server reads the `main` branch. The filename [microservice-produits.properties](microservice-produits.properties) matches the client's `spring.application.name`.

### Change the number of products displayed

1. Edit `mes-configs.limitDeProduits` and push the change to `main`.
2. Check the value under `propertySources` on [Config Server](http://localhost:9101/microservice-produits/default).
3. For lab 2.1, restart the product service and open the [product list](http://localhost:9001/Produits).

The limit applies to the HTTP response. All six products remain in H2. This repository is public. Keep secrets and private credentials out of it.
