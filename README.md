# Pod Téléverseur

Application de bureau pour déposer des vidéos par lot sur une plateforme Esup-Pod, sans passer par le formulaire du site vidéo par vidéo.

Ce dépôt sert uniquement à diffuser l'application. Le code source n'y est pas.

## Télécharger

| Système | Fichier |
|---|---|
| Windows | [PodTeleverseur-Windows-Setup.exe](https://github.com/caine777-data/podteleverseur-releases/releases/latest/download/PodTeleverseur-Windows-Setup.exe) |
| macOS | [PodTeleverseur-macOS.dmg](https://github.com/caine777-data/podteleverseur-releases/releases/latest/download/PodTeleverseur-macOS.dmg) |

Les versions précédentes et leurs notes sont dans l'onglet [Releases](https://github.com/caine777-data/podteleverseur-releases/releases).

## Installer

L'application n'est pas signée par un certificat payant : l'avertissement du premier lancement est attendu.

- **Windows** : double-cliquez sur le fichier téléchargé. Si Windows affiche « Windows a protégé votre ordinateur », cliquez sur *Informations complémentaires*, puis sur *Exécuter quand même*.
- **macOS** : ouvrez le fichier `.dmg` et glissez Pod Téléverseur dans *Applications*. Au premier lancement, faites un clic droit sur l'application, puis choisissez *Ouvrir*.

## Mises à jour

Au démarrage, Pod Téléverseur vérifie si une nouvelle version existe et vous propose de l'installer.

## Contenu du dépôt

- `version.json` : numéro de la dernière version, lu par l'application au démarrage.
- `etat.json` : état du service, lu par l'application au démarrage.
