<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/logo-clair.svg">
  <img src="media/logo-sombre.svg" alt="Azote" width="380">
</picture>

### Azote, dans la poche.

**Français** · [English](README.en.md)

[**Télécharger**](#télécharger) · [**Installer**](#installer) · [**Azote sur PC**](https://github.com/ManBoyx/azote)

</div>

![Trois téléphones avec Azote : une page en mode sombre, l'accueil et l'interface en colonne](media/couverture.webp)

Un navigateur Android de 3 Mo, avec un bloqueur de publicités, un mode sombre pour tous les sites et trois interfaces au choix. Il est écrit en Kotlin, sans bibliothèque d'interface.

> [!NOTE]
> C'est une **alpha**. Elle marche, mais elle est toute jeune : garde un autre navigateur sous la main.

## Choisis ton interface

Azote te le demande à la première ouverture. Tu peux changer d'avis dans les réglages, et ça se voit tout de suite.

| En bas | Colonne | Pastille |
|:---:|:---:|:---:|
| ![L'interface en bas](media/accueil.webp) | ![L'interface en colonne](media/colonne.webp) | ![L'interface en pastille](media/pastille.webp) |
| Tout sous le pouce | Comme sur le PC | La page en entier |

## Ce qu'il fait

| Lire | Ranger | Régler |
|:---:|:---:|:---:|
| ![Une page de Wikipédia en mode sombre](media/page.webp) | ![Les onglets ouverts](media/onglets.webp) | ![Le menu d'une page](media/menu.webp) |

- **Les publicités disparaissent**, avec les listes d'uBlock Origin.
- **Les sites clairs s'assombrissent.** Tu peux couper le mode sombre site par site.
- **Les onglets s'endorment.** Seuls les derniers regardés restent en mémoire, de un à trois selon ton téléphone. Les autres reviennent là où tu en étais.
- **Les onglets privés** ne vont ni dans l'historique, ni dans les onglets gardés à la fermeture.
- **L'import** reprend les favoris et l'historique de plusieurs navigateurs à la fois, à partir de leurs fichiers d'export.
- **Les liens des autres applications** s'ouvrent dans Azote, et « retour » te ramène d'où tu viens.
- **Tes données restent sur le téléphone.** La caméra, le micro et la position ne sont demandés que si un site en a besoin.

## Télécharger

| | Azote léger | Azote |
|---|---|---|
| **Fichier** | [**Azote-leger.apk**](https://github.com/ManBoyx/azote-android-apk/releases/latest/download/Azote-leger.apk) | [**Azote-arm64.apk**](https://github.com/ManBoyx/azote-android-apk/releases/latest/download/Azote-arm64.apk) |
| **Pour qui** | Presque tout le monde | Ceux qui veulent le vrai uBlock Origin |
| **Moteur** | Celui d'Android (WebView) | Celui de Firefox (GeckoView) |
| **Taille** | 3 Mo | 104 Mo |
| **Bloqueur** | Le nôtre, avec les listes d'uBlock Origin Lite | uBlock Origin, tel quel |
| **Mode sombre** | Celui du moteur | Persienne, comme sur le PC |
| **Téléphone** | Android 10 ou plus | Android 10 ou plus, 64 bits (arm64) |

Dans le doute, prends **Azote léger**. Les deux peuvent être installés côte à côte.

## Installer

1. Télécharge l'APK depuis ton téléphone, puis ouvre-le.
2. Android te demande d'autoriser l'installation depuis ton navigateur : accepte.
3. Au premier lancement, choisis ton interface et mets Azote par défaut si tu veux.

**Pour une nouvelle version,** installe-la par-dessus l'ancienne : tes onglets, tes favoris et tes réglages restent.

<details>
<summary><b>Vérifier un fichier</b></summary>

<br>

Les empreintes sont dans [SHA256SUMS.txt](https://github.com/ManBoyx/azote-android-apk/releases/latest/download/SHA256SUMS.txt). Sur un ordinateur, dans le dossier des APK :

```sh
sha256sum --ignore-missing -c SHA256SUMS.txt
```

</details>

## Ce qui manque encore

- Dans Azote léger, effacer les cookies des onglets privés quand on les ferme
- L'import des mots de passe
- Les mises à jour automatiques
- L'interface en anglais

## Ce dépôt

Il contient les versions à télécharger, pas le code d'Azote.

## Merci à

- [uBlock Origin](https://github.com/gorhill/uBlock) et [uBlock Origin Lite](https://github.com/uBlockOrigin/uBOL-home), de Raymond Hill et ses contributeurs, sous GPL-3.0
- [GeckoView](https://github.com/mozilla-firefox/firefox), de Mozilla, sous MPL-2.0
- [Inter](https://github.com/rsms/inter), de Rasmus Andersson, sous OFL 1.1

Dans les captures, les pages « Azote » et « Néon » viennent de Wikipédia, sous CC BY-SA 4.0.
