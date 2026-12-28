# Rulehollow: your rule, their town

A browser town sim for Pollinations Quest #24033. Pass, amend or repeal laws and watch eight AI residents argue, adapt, protest and remember.

## Set up
1. Create a public GitHub repository and upload these files.
2. Turn on Settings > Pages (deploy from `main`, root).
3. At https://enter.pollinations.ai/keys create an App Key. Add your exact Pages URL, ending in `/`, as a Redirect URI (add `http://localhost:8000/` for local play).
4. Put the `pk_` key in `config.js`. Never commit an `sk_` key.

Local run: `python3 -m http.server 8000`, then open http://localhost:8000/

## How it works
- Sign-in: Pollinations Pay (OAuth code flow with PKCE). The player's scoped key stays in `sessionStorage`.
- Default model: `openai/gpt-5.4-nano`. Other models are optional; paid ones are labelled.
- Each AI turn reads laws, memories, relationships, economy and open story threads; its changes persist into later turns.
- Between turns, schedules, movement, wages and prices run locally. AI turns need sign-in and use the player's balance.
- The town pauses while the tab is hidden.

## Submit to the quest
Check that the repository was created after issue #24033 opened, test sign-in on the live URL (desktop and iPad Safari), take a screenshot, then file the [app submission form](https://github.com/pollinations/pollinations/issues/new?template=app-submission.yml) with `#24033` in **Quest**. Claim at https://enter.pollinations.ai/quests.

Made with [Pollinations](https://pollinations.ai). MIT licence.
