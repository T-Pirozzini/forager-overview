# Forager

A seasonal field guide and a private map for wild food.

[App Store](https://apps.apple.com/us/app/forager/id6453358754) · [Google Play](https://play.google.com/store/apps/details?id=com.tpiro.flutter_forager_app) · [Full write-up on tpiro.dev](https://tpiro.dev/forager)

> This repository is a description of the app. The source is private.

<p>
  <img src="https://tpiro.dev/assets/forager/forager-2026-card.jpg" width="220" alt="A field card" />
  <img src="https://tpiro.dev/assets/forager/forager-2026-id.jpg" width="220" alt="The identification checklist" />
  <img src="https://tpiro.dev/assets/forager/forager-2026-signin.jpg" width="220" alt="The sign-in screen" />
</p>

## What it does

Forager came out in 2023 as a map where friends shared foraging spots. In 2026 I rebuilt it around a different question: what is worth looking for right now, where I live?

The home screen shows what is in season. Each species has a field card with when and where to look, its look-alikes, and an identification checklist. The app never tells you a specimen is safe to eat.

## What's interesting in the code

- **Cards that say they are drafts.** The field cards are drafted by AI from regional references and say so at the top, with a count of how many people have checked them.
- **Every point must be true.** Identification is a checklist, and every point has to be true before you call it. The dangerous look-alikes get their own cards.
- **In season, from open data.** What is being found near you comes from openly licensed observations on GBIF. Photos on the cards are from Wikimedia Commons, each credited with its licence.
- **Who can see a spot is decided on the server.** Sharing has levels: nobody, friends, close friends or named people. A server function keeps a flat list on every spot of who may see it, and rewrites it when the spot or a friendship changes. The change is going out in stages so older versions of the app keep working.

## Built with

| | |
|---|---|
| App | Flutter with Riverpod |
| Maps | Google Maps |
| Backend | Firebase: Firestore, Auth, Storage and Cloud Functions in TypeScript |
| Data | GBIF observations, Wikimedia Commons photos |
| Ads | AdMob |
| History | 480 commits since April 2023, version 4.6.1 |

## Credit

Built with [Richard Au](https://github.com/au-richard).

## Contact

I'm happy to walk through the code on a call. [tpiro.dev](https://tpiro.dev)
