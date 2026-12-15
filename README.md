# Clairière

**Voyez ce qui remplit vos disques, et libérez la place en quelques clics.**
Clairière analyse vos disques à toute vitesse, dessine une carte de vos dossiers selon leur poids et nettoie les caches qui grossissent en silence. Gratuit, pour Linux, Windows et macOS, en sept langues.

## Télécharger

Chaque envoi sur `main` publie automatiquement de nouveaux installateurs. Les boutons ci-dessous téléchargent toujours la **dernière version**, en un clic.

| Système | Télécharger | Fichier |
|---|---|---|
| 🐧 **Linux** (Debian, Ubuntu et dérivés) | [**Télécharger le .deb**](https://github.com/ergen35/clairiere/releases/latest/download/Clairiere-Linux-x64.deb) | `Clairiere-Linux-x64.deb` |
| 🪟 **Windows** (64 bits) | [**Télécharger l'installateur**](https://github.com/ergen35/clairiere/releases/latest/download/Clairiere-Windows-x64-Setup.exe) | `Clairiere-Windows-x64-Setup.exe` |
| 🍎 **macOS** (Intel ; fonctionne aussi sur Apple Silicon) | [**Télécharger le .dmg**](https://github.com/ergen35/clairiere/releases/latest/download/Clairiere-macOS-x64.dmg) | `Clairiere-macOS-x64.dmg` |

Numéro de version, notes et anciennes versions : [page des releases](https://github.com/ergen35/clairiere/releases).

### Installer

- **Linux** : `sudo apt install ./Clairiere-Linux-x64.deb`, puis ouvrez Clairière depuis le menu des applications.
- **Windows** : lancez le `.exe`. Les installateurs ne sont pas encore signés : si SmartScreen affiche « Windows a protégé votre ordinateur », choisissez *Informations complémentaires* puis *Exécuter quand même*.
- **macOS** : ouvrez le `.dmg` et glissez Clairière dans *Applications*. Au premier lancement, faites un clic droit → *Ouvrir*, ou allez dans *Réglages Système → Confidentialité et sécurité → Ouvrir quand même*. Pour tout compter, autorisez Clairière dans *Accès complet au disque* (l'application propose le lien quand des dossiers lui sont fermés).

## Aperçu

![La carte des dossiers en anneaux](docs/screenshots/carte.png)

![Le nettoyage des caches](docs/screenshots/nettoyage.png)

*Captures prises sur un dossier personnel factice.*

## Ce que fait Clairière

- **Analyse rapide** : un moteur écrit en Rust parcourt les disques et les dossiers en parallèle.
- **Carte des dossiers** : rectangles ou anneaux, pour repérer d'un coup d'œil ce qui pèse.
- **Gros fichiers** et **dossiers de projets recréables** (dépendances, builds) faciles à retrouver.
- **Suppression protégée** : vers la corbeille ou définitive, avec des règles qui refusent les dossiers critiques de chaque système.
- **Nettoyage des caches en un clic**, avec les tailles récupérables affichées avant d'agir :
  - tous systèmes : corbeille, navigateurs, outils de développement (npm, pip, Go, Playwright, modèles Hugging Face et PyTorch…), Docker ;
  - Linux : miniatures, paquets téléchargés, journaux, versions Snap et composants Flatpak inutilisés ;
  - Windows : fichiers temporaires, cache Internet, rapports de plantage ;
  - macOS : journaux, données Xcode, simulateurs, Homebrew.
- **Emplacements personnels** à ajouter, et **nettoyage à l'ouverture** si vous le souhaitez.
- **Sept langues** : anglais (par défaut), français, espagnol, allemand, chinois, coréen, russe. La langue est demandée au premier démarrage et se change à tout moment depuis la barre latérale.

## Construire soi-même

Il faut Node.js et Rust, plus `dpkg-deb` pour le paquet Linux.

```sh
npm install
npm run build        # compile l'interface et le moteur pour le système en cours
npm run package      # Linux : paquet .deb dans release/
npm run package:win  # Windows : installateur .exe dans release/ (à lancer sur Windows)
npm run package:mac  # macOS : image .dmg dans release/ (à lancer sur un Mac)
./clairiere          # Linux et macOS : lance l'application depuis le projet
```

L'intégration continue fabrique les installateurs à chaque envoi sur GitHub et publie une release à chaque envoi sur `main`.

## Vérifier

- `npm run test:e2e` pilote la vraie application sur un dossier personnel factice créé dans `/tmp` : les vrais fichiers et les vraies commandes système ne sont jamais touchés.
- `node scripts/safety-check.mjs` vérifie les règles de protection de Windows, macOS et Linux depuis n'importe quel système (aucun fichier n'est touché).
- `scripts/look.mjs` ouvre l'application sur le vrai ordinateur en lecture seule. Ses captures, dans `shots/`, montrent de vrais noms de dossiers et restent hors du dépôt.

## Organisation

- `engine/` : moteur d'analyse et de suppression en Rust (Linux, Windows, macOS).
- `electron/` : côté bureau, dont les règles de protection de chaque système (`safety.ts`), les disques (`disks.ts`) et le catalogue des caches (`targets.ts`).
- `src/` : interface React.
- `shared/` : ce que l'interface et le côté bureau ont en commun, dont les traductions (`shared/locales/`).

Pour ajouter ou corriger une langue : `shared/locales/en.ts` est la référence, chaque autre fichier doit donner les mêmes phrases (la compilation échoue sinon).

## Auteur

Développé par **Serge Eric Hotegni** ([github.com/ergen35](https://github.com/ergen35)).
Historique des versions : [CHANGELOG.md](CHANGELOG.md).
