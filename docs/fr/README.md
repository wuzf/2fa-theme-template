# Modèle de thème pour 2FA

<!-- README_LANGUAGE_NAV_START -->

[English](../../README.md) · [简体中文](../zh-CN/README.md) · [繁體中文](../zh-TW/README.md) · [日本語](../ja/README.md) · [한국어](../ko/README.md) ·
[Deutsch](../de/README.md) · **[Français](README.md)** · [Español](../es/README.md) · [Português (Brasil)](../pt-BR/README.md) · [Italiano](../it/README.md) ·
[Русский](../ru/README.md) · [Türkçe](../tr/README.md) · [Bahasa Indonesia](../id/README.md) · [Tiếng Việt](../vi/README.md) · [ไทย](../th/README.md)

<!-- README_LANGUAGE_NAV_END -->

Ce modèle de thème v2 (`themeApiVersion: 2`, `kind: "app"`, SDK API 1) permet de personnaliser toute l’interface de [2FA](https://github.com/wuzf/2fa) dès la version 2.0.0. Il est prêt à installer et propose les comptes groupés ou à plat, la recherche, le tri, le filtre par service, la copie du code actuel et du suivant, le compte à rebours, les compteurs HOTP et leurs erreurs, les menus des comptes, la page **Gérer**, les messages d’état, la version et les liens du projet. Il prend en charge 15 langues, les modes clair et sombre et le clavier. Son aspect sobre facilite la personnalisation.

## 1. Prérequis

- [Node.js](https://nodejs.org/) 20 ou version ultérieure
- [git](https://git-scm.com/)

## 2. Créer son dépôt

Sur GitHub, choisissez **Use this template → Create a new repository** ou clonez le modèle.

```sh
git clone https://github.com/wuzf/2fa-theme-template my-2fa-theme
cd my-2fa-theme
```

Dans `LICENSE`, remplacez le nom du titulaire de `Copyright (c) 2026 2FA Theme Contributors` par le vôtre.

## 3. Installer les dépendances

```sh
npm ci
```

## 4. Ouvrir l’aperçu de développement

```sh
npm run dev
```

Ouvrez <http://127.0.0.1:4201>. Si le port est occupé, utilisez `PORT=4300 npm run dev`. L’aperçu simule les comptes et l’horloge. Les appels sont consignés sans copier ni enregistrer de données. Les textes de l’application hôte sont en anglais uniquement. Après avoir ajusté la mise en page, vérifiez le résultat sur une instance réelle à l’étape 10.

Les liens en haut de page activent le mode sombre, le chinois et le mode compact. Ils simulent aussi le chargement, une liste vide, un échec de lecture, la déconnexion, une connexion non confirmée, des changements hors ligne en attente, des comptes masqués ou un compteur HOTP à vérifier. Vous pouvez ajouter `?state=offline&scheme=dark&lang=zh-CN` à l’URL.

## 5. Fichiers à modifier

| Chemin                  | Rôle                                                                                                                    |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `theme.config.js`       | **Commencez ici.** Manifeste avec identifiant, nom, version, auteur, description, feuilles de style et paramètres.      |
| `src/theme.js`          | Pages, cartes de compte, états et événements. Repérez les mentions `Customise:`.                                        |
| `src/menu.js`           | Groupes, fonctions de l’hôte et ordre d’affichage sur la page **Gérer**.                                                |
| `src/i18n.js`           | Textes du thème en 15 langues, clés de l’hôte et traductions de secours en anglais.                                     |
| `src/hostAppearance.js` | Couleurs, arrondis et polices des boîtes de dialogue, menus et notifications de l’hôte, à harmoniser avec `tokens.css`. |
| `src/styles/tokens.css` | Variables de couleur, police et espacement pour les modes clair et sombre.                                              |
| `src/styles/theme.css`  | Mise en page et composants.                                                                                             |
| `dev/`                  | Aperçu de développement exclu du paquet.                                                                                |
| `scripts/`              | Scripts de construction, serveur de développement, validation et tests.                                                 |
| `tests/`                | Tests.                                                                                                                  |

1. Dans `theme.config.js`, modifiez `id`, `name`, `author`, `description` et commencez avec `version` à `0.1.0`. Gardez le même `id` après publication pour identifier la série.
2. Remplacez `#/theme/my-2fa-theme/` par `#/theme/<id>/` dans `src/theme.js` et modifiez `name` dans `package.json`.
3. Harmonisez les couleurs dans les deux fichiers (`src/styles/tokens.css` + `src/hostAppearance.js`). Un test les compare.
4. Si vous remplacez le préfixe `tpl-`, faites-le dans le JS, le CSS et les tests.

## 6. Règles de validation et de fonctionnement

- **Ne calculez aucun code.** Affichez uniquement `otp.current` / `otp.next` de l’instantané. Lors du même clic, appelez `sdk.otp.readCopyTarget()` → `sdk.otp.copy()` sans `await` entre les deux. Renvoyez le ticket intact, sans le mettre en cache, le copier ni en fabriquer un.
- Pour ajouter, modifier, supprimer, importer, exporter, régler les préférences, se connecter ou se déconnecter, ouvrez les dialogues de l’hôte avec `sdk.host.open()`. Aucun appel direct à `/api/`.
- **Aucune nouvelle tentative HOTP automatique.** Si le résultat est incertain ou à vérifier, affichez l’état et laissez l’utilisateur choisir **Vérifier le compteur** (`sdk.otp.reconcile()`).
- Incluez les dépendances localement. Évitez tout CDN et toute ressource distante, y compris polices, images, CSS et JS. Seuls JS, CSS, JSON, PNG, JPEG, WebP, GIF, WOFF2 et les TXT sous `licenses/` sont autorisés. Excluez HTML, SVG et les fichiers source map.
- Le paquet est public. N’y placez aucune clé, aucun jeton ni aucune donnée personnelle.
- Limitez les styles à `.tpl-theme` pour préserver les dialogues de l’hôte. Placez `:hover` uniquement dans `@media (hover: hover)` et ajoutez `:active` au même sélecteur dans `@media (hover: none)`. Gardez `[hidden] { display: none !important }` et un `:focus-visible` bien visible.
- Traduisez les textes du thème dans les 15 langues. Utilisez `sdk.i18n.t(key)` pour les noms des fonctions de l’hôte.
- En v2, chaque réglage possède un libellé fixe. Combinez le chinois et l’anglais comme dans `"信息密度 / Density"`.
- Utilisez seulement `#/theme/<id>/...`. N’enregistrez aucun Service Worker et ne videz pas les caches. Rechargez avec `sdk.lifecycle.requestReload()` au lieu de `location.reload()`.
- Après déconnexion ou si la connexion reste à confirmer, affichez le bon accès à la connexion. Ne simulez pas l’état réel avec des données fictives.

## 7. Tests

```sh
npm test
```

`npm test` exécute les fichiers de `tests/` un par un dans des processus distincts limités à 512 Mo et 180 secondes chacun. Évitez `node --test tests/`. Si une comparaison du DOM échoue, Node affiche tout le graphe d’objets de happy-dom et peut épuiser la mémoire. Pour filtrer par nom avec les mêmes limites, utilisez la commande suivante.

```sh
npm test -- menu-order
```

Pour un seul fichier, conservez la limite de mémoire.

```sh
node --max-old-space-size=512 --test tests/menu-order.test.js
```

Comparez les éléments DOM avec `assert.ok(a === b)` et évitez `assert.equal(a, b)`. Sans `HOST_ROOT`, les tests nécessitant l’hôte sont ignorés (étape 9). Vérifiez le format avec `npm run format:check` et corrigez-le avec `npm run format`.

## 8. Créer le paquet

```sh
npm run build
```

Le paquet, la somme de contrôle et le manifeste sont respectivement `dist/2fa-theme.zip`, `dist/2fa-theme.zip.sha256`, `dist/2fa-theme.json`. Le processus recense les fichiers et calcule les tailles et les empreintes SHA-256 à partir des octets réels. Des sources identiques donnent le même ZIP. Tout `src/` est inclus. Placez les polices et images dans `assets/` et leurs licences dans `licenses/`. Le fichier `LICENSE` devient `licenses/LICENSE.txt`.

## 9. Valider avec le projet principal

Clonez 2FA à côté du modèle et installez ses dépendances.

```sh
git clone https://github.com/wuzf/2fa ../2fa
npm ci --prefix ../2fa
```

Vérifiez le paquet avec l’importateur réel de l’hôte et lancez les tests avec son script.

```sh
HOST_ROOT=../2fa npm run test:host
HOST_ROOT=../2fa npm test
```

Windows PowerShell

```powershell
$env:HOST_ROOT = '../2fa'
npm run test:host
npm test
```

En cas de succès, `test:host` affiche l’identifiant du thème et `packageId` (empreinte du contenu).

## 10. Tester dans sa propre instance

Dans votre instance, ouvrez **Apparence et thèmes → Importer un thème** et choisissez `dist/2fa-theme.zip`. Après installation, consultez l’aperçu avec les données de démonstration (valable cinq minutes), puis cliquez sur **Appliquer l’apparence**. Vérifiez les points suivants.

- Largeurs 320 / 390 / 768 / 1440, modes clair et sombre, noms longs et plusieurs langues.
- Listes groupées et à plat, tous les tris, recherche et filtre par service.
- Copie des codes actuel et suivant, copie HOTP et vérification du compteur.
- Menus des comptes, chaque entrée de **Gérer**, clavier et retour du focus à la fermeture des dialogues.
- Enregistrement, message de synchronisation en attente hors ligne, déconnexion et reconnexion.
- En cas de problème, `https://your-domain/?safeMode=1` désactive temporairement le thème.

## 11. Publier

- **Catalogue personnel.** Dans un dépôt GitHub public, placez `catalog.json` à la racine de `main` et le paquet dans `themes/<id>/2fa-theme.zip`. La commande `npm run catalog` du catalogue officiel peut générer l’index. Ajoutez ensuite `owner/repository` dans **Apparence et thèmes → Catalogues de thèmes** pour installer le thème.
- **Catalogue communautaire officiel.** Suivez `CONTRIBUTING.md` dans [wuzf/2fa-theme-mytheme](https://github.com/wuzf/2fa-theme-mytheme) et envoyez une PR avec `2fa-theme.zip`, `theme.json`, `LICENSE` dans `themes/<id>/`.

## 12. Mettre à jour le thème

Conservez `id`, augmentez `version` dans `theme.config.js` (SemVer, `0.1.0` → `0.2.0`), reconstruisez puis réimportez le paquet ou remplacez-le dans le catalogue. Un paquet de même identifiant remplace la version installée. Gardez la valeur de `key` et le type de chaque réglage pour préserver les choix des utilisateurs. L’ajout de `capabilities` suspend les mises à jour automatiques du thème.

## 13. Documentation de référence

- [THEME_APP_SDK.md](https://github.com/wuzf/2fa/blob/main/docs/THEME_APP_SDK.md) décrit le montage, le format, l’instantané et les méthodes du SDK, les accès à l’hôte et les vérifications avant publication.
- [THEMES.md](https://github.com/wuzf/2fa/blob/main/docs/THEMES.md) couvre l’installation, les catalogues, les mises à jour automatiques et le mode sans échec.

## Licence

Le modèle est sous licence [MIT](../../LICENSE). Indiquez votre nom dans `LICENSE` et placez les licences des polices, images et autres ressources tierces dans `licenses/`.
