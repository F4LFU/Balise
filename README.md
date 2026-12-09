# Balise APRS mobile

![Ma balise APRS](balise-aprs-illustration.png)
Une page web qui transforme un téléphone en balise APRS (AX.25, AFSK 1200 bauds) reliée à une radio par la prise casque. Développée par **F4LFU**.

**Application : https://f4lfu.github.io/Balise/**

> Réservée aux radioamateurs autorisés à émettre. Chacun reste responsable de ses émissions.

## Fonctions

- Balises **Position**, **Météo** (température, humidité, pression) et **Statut**
- Position fixe ou **position réelle lue sur le GPS** du téléphone
- Fonctionne **sans internet** après la première ouverture
- Son AFSK généré par le téléphone, déclenchement de la radio par VOX
- Émission automatique avec intervalle et variation réglables
- Journal des émissions, thème clair ou sombre
- Réglages conservés dans le téléphone

## Matériel

- Un téléphone avec navigateur récent et GPS
- Une radio VHF avec VOX
- Un câble prise casque vers entrée micro, **avec atténuateur**

## Démarrage rapide

1. Ouvrir l'application dans Chrome et attendre « Hors connexion : prêt » (carte *Branchement*).
2. Menu ⋮ → *Ajouter à l'écran d'accueil*.
3. Saisir son indicatif, puis *Enregistrer*.
4. Modifier la balise : *Position réelle (GPS)*, puis *Tester le GPS*.
5. Brancher la radio (144.800 MHz), monter le volume, puis *Démarrer*.

## Exemple de trame

```
/090158z4712.85N/00451.60E- Test gps
```

L'application l'affiche avec des espaces pour la lecture : `/090158z 4712.85N/00451.60E - Test gps`.

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | Application complète (interface, AX.25, AFSK) |
| `sw.js` | Fonctionnement hors connexion |
| `manifest.webmanifest` | Installation sur l'écran d'accueil |
| `icon-192.png`, `icon-512.png` | Icônes |

## Limites

- Émission seulement : pas de réception ni de messagerie APRS.
- L'écran doit rester allumé et l'application au premier plan.
- Version en développement (V0.4).

73 de F4LFU
