# App store Silexperience pour Umbrel

Un store communautaire Umbrel, pour installer les apps maison en un clic sur sa box.

## Ajouter le store sur son Umbrel

1. Ouvrir l'Umbrel, aller dans **App Store**, puis **Community App Stores** (menu ⋯ en haut à droite).
2. Coller l'URL de ce dépôt :

   ```
   https://github.com/Silexperience210/umbrel-store
   ```

3. **Add**. Les apps du store apparaissent dans l'App Store.

Ou en ligne de commande, depuis la box :

```sh
sudo umbreld client app-stores.create --url https://github.com/Silexperience210/umbrel-store
```

## Les apps

| App | Ce qu'elle fait | Dépôt du code |
|---|---|---|
| **Ristretto** (`silex-ristretto`) | Wallet Bitcoin résistant au quantique (PQSB d'Espresso Systems), via le nœud Bitcoin de la box. Expérimental. | [Silexperience210/ristretto](https://github.com/Silexperience210/ristretto) |

## Structure

```
umbrel-app-store.yml     id + nom du store
silex-ristretto/         un dossier par app, nommé exactement comme son id
  umbrel-app.yml         fiche affichée dans l'interface
  docker-compose.yml     ce que la box lance
  icon.png               icône carrée (512×512)
  gallery/               captures 16:9 (1440×900)
  data/.gitkeep          volume de l'app
```

L'icône et les captures sont hébergées ici parce que ce dépôt est public : un dépôt de code privé
donnerait une fiche sans images. Ce dépôt ne contient que des manifestes et des médias, aucun code
source.
