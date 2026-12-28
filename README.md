# Sico Studios website

A general studio site, with one folder per game. Plain HTML, no build step.

- `index.html`: Sico Studios home page with the list of games and apps
- `privacy.html`: links to each game's privacy policy
- `unlatch/index.html` and `unlatch/privacy.html`: the Unlatch page and its policy
- `citadel-nights/index.html` and `citadel-nights/privacy.html`: the Citadel Nights – City Defense page (screenshots in `citadel-nights/img/`, from the Play screenshots) and its privacy policy and credits (the game's Settings link here; also the App Store Support URL, `privacy.html#contact`)
- `fixer-frenzy/index.html` and `fixer-frenzy/privacy.html`: the Fixer Frenzy page (screenshots in `fixer-frenzy/img/`) and its privacy policy and credits (Play privacy policy URL: https://sico112.github.io/fixer-frenzy/privacy.html). Update the policy when the game's ads, purchases or multiplayer data change. No counts that go stale (projects, players, languages) in the texts; screenshots are taken from the game with `--screenshot` (see its CLAUDE.md). `fixer-frenzy/licences.html` holds the licence texts; it is made by `tools/licences_page.py` in the game's repository, don't edit it by hand.
- `app-ads.txt`: for AdMob; it must stay at the site root and covers all games

## Before publishing

The policy details (name, address, date) are filled in (14 October 2026).

`app-ads.txt` holds the AdMob publisher ID (pub-5691393174561128).

The game is called Unlatch and the shown developer brand is Sico Studios (it was Sico Games;
the email address and URLs keep the old name).

## Publishing on GitHub Pages (free)

`app-ads.txt` must be at the root of the site, so use a *user site*:

1. On GitHub, create a new **public** repository named exactly `sico112.github.io`.
2. Upload the contents of this folder (not the folder itself) to it.
3. In the repository, open Settings › Pages and set Source to "Deploy from a branch", branch `main`, folder `/ (root)`.
4. After a minute the site is live at https://sico112.github.io.
5. Play Console developer account website: https://sico112.github.io
6. Unlatch store listing privacy policy URL: https://sico112.github.io/unlatch/privacy.html

A new game gets its own folder (copy `unlatch/`) and a card on the home page.

Optional: buy a domain such as sicogames.com and set it under Settings › Pages ›
Custom domain. app-ads.txt then has to be reachable at that domain's root.
