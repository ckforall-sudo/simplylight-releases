# SimplyLight

**Français** · [English](#english)

SimplyLight, pour Philips Hue, met vos lampes dans la barre des menus du Mac : pièces, groupes, couleurs, scènes, effets animés et mode musique. Gratuit.

Ce dépôt ne contient que les versions publiées de l'app (onglet **Releases**). Le code source n'y est pas.

## Installation

1. Ouvrez l'onglet **Releases** et téléchargez `SimplyLight-<version>.dmg` de la dernière version.
2. Ouvrez le DMG et glissez **SimplyLight** dans **Applications**.
3. Lancez SimplyLight : son icône apparaît dans la barre des menus. Choisissez votre pont, puis appuyez sur son bouton.

Configuration requise : **macOS 15 ou plus récent**, Apple silicon ou Intel, et un pont Philips Hue sur le même réseau.

L'app est signée Developer ID et notarisée par Apple. Les mises à jour sont signées.

## Vie privée

- Aucune donnée collectée par nous. L'app parle au pont sur le réseau local.
- Pour trouver le pont, elle interroge aussi le service de découverte de Philips Hue (discovery.meethue.com), qui voit alors l'adresse IP.
- Les mises à jour viennent de notre site et de GitHub.
- Le son du micro (mode musique) est analysé sur le Mac, jamais enregistré ni envoyé.

## Effets lumineux

Les effets et le mode musique font varier la lumière. Ne les utilisez pas en présence d'une personne sensible aux lumières changeantes (épilepsie photosensible).

## Vérifier le téléchargement (SHA-256)

Placez `SHA256SUMS` dans le même dossier que le DMG, puis dans le Terminal :

```bash
shasum -a 256 -c SHA256SUMS
```

App indépendante, sans lien avec Philips Hue ni Signify, seuls responsables : ses auteurs. Elle contient du code de HueBar (MIT) et de Sparkle (MIT) ; leurs licences sont dans l'app.

---

## English

SimplyLight, for Philips Hue, puts your lights in the Mac menu bar: rooms, groups, colors, scenes, animated effects and a music mode. Free.

This repository only holds the published versions of the app (**Releases** tab). The source code is not here.

### Install

1. Open the **Releases** tab and download `SimplyLight-<version>.dmg` from the latest version.
2. Open the DMG and drag **SimplyLight** to **Applications**.
3. Launch SimplyLight: its icon appears in the menu bar. Choose your bridge, then press its button.

Requires **macOS 15 or later**, Apple silicon or Intel, and a Philips Hue bridge on the same network.

The app is signed with a Developer ID and notarized by Apple. Updates are signed.

### Privacy

- We collect no data. The app talks to the bridge over the local network.
- To find the bridge, it also asks the Philips Hue discovery service (discovery.meethue.com), which then sees the IP address.
- Updates come from our site and GitHub.
- Microphone sound (music mode) is analyzed on the Mac, never recorded or sent.

### Light effects

Effects and the music mode make the light vary. Do not use them around anyone sensitive to changing lights (photosensitive epilepsy).

Independent app, not affiliated with Philips Hue or Signify; its authors alone are responsible. It contains code from HueBar (MIT) and Sparkle (MIT); their licenses are inside the app.
