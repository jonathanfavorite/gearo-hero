# GearoHero

GearoHero is a planned open-source web app for looking up World of Warcraft
characters and saving favorites for quick access. Netlify is the intended host.

## First user journey

1. Enter a character name to look up your own character or another player's.
2. If the name matches multiple characters, show the realm and region so the
   player can pick the right one.
3. Show the character's stats and equipped gear by slot, including armor and
   weapons. Link back to the original Armory profile.
4. Let the player save a character, reopen it later, and remove it from favorites.
   Keep characters with the same name on different realms distinct.

## Where to start

Jonathan found character data in the source of a WoW Armory profile page.
Start with a public example and document where the data lives, which fields
are available, and how to identify the character. Verify permitted access and
compare the available official API data before choosing a retrieval method.
Treat name search and loading a known profile as separate problems.

Build the first lookup around one known character. Check the displayed stats
and gear against the profile. Add a small test fixture for the fields used.
Keep data extraction separate from the UI so a source change is easy to fix.
Distinguish missing gear, an unknown character, and an unavailable data source.
Explore additional public profile fields once the basic lookup works.

## Project status

This repository starts with planning only. The framework, data source,
favorites storage, and license are open decisions. No build, test, or deploy
commands exist yet. Document them when the app is scaffolded. If an API
requires credentials, keep them server-side and out of version control.
