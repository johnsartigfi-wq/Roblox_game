# Roblox Game Build Plan

A brief for Claude Code. Hand this file to your Claude at the start of a session and say: "Read this plan and start at Phase 0."

## The goal

Build, publish and grow one original Roblox game, with the owner learning the craft along the way. Success is measured in this order:

1. A demo the owner has played and wants to keep building.
2. A game that is live, stable and fun for a first-time player.
3. Players who come back the next day.
4. Revenue, once the earlier ones are true.

This is achievable. The code is the fast part with Claude's help. The part that takes patience is finding players and improving the game from what they do. The plan gives that part as much room as the build.

## How to work with the owner

- The owner may be new to Roblox Studio and to code. Explain what each step does in plain words, and let them make the game design choices.
- Before Phase 1, ask the owner the questions in "Decisions for the owner" below. Do not guess them.
- Work in small steps that can be played and seen. End each session with the game in a runnable state and a short note of what changed.
- Roblox changes its tools, fees and rules often. Before relying on a specific number, API or policy, check the current Roblox Creator Hub documentation (create.roblox.com/docs). Treat anything in this file as a starting point to verify.
- Ask before any step that spends money, publishes publicly or changes monetization.

## Keeping track between sessions

You start each session without memory of the last one, so the project has to carry its own state.

- Keep a `PROGRESS.md` at the project root with: the current phase, what is done, what is next, the owner's decisions and feedback, and any open problems.
- Read `PROGRESS.md` and `CLAUDE.md` at the start of every session before doing anything else. Update `PROGRESS.md` before the session ends.
- Keep a "Later" list in the same file. When the owner or you think of a feature that is not part of the current phase, write it there and carry on. This keeps the game small enough to finish without losing good ideas.

## Seeing the game

You cannot play the game yourself, so do not report something as working because the code looks right.

- Check what you can directly: run the linter and tests, and read Studio's Output window through the Studio MCP server if it is connected.
- For anything about feel, layout or what appears on screen, ask the owner to play and tell you what happened, or to send a screenshot or paste the Output window.
- Say plainly which things you verified yourself and which are waiting on the owner's playtest.

## What lives where

- **In files, under git:** all scripts, config, and the project structure Rojo syncs.
- **In Studio:** the map, terrain, lighting and anything built by hand with parts. Rojo does not put these in files by default.
- Have the owner save the place file to the project folder and publish to Roblox regularly, so hand-built work is never held in one unsaved Studio window. Tell them when a session has changed something they need to save.

## What the owner needs

- A computer running Windows or macOS with Roblox Studio installed. Studio does not run on Linux or in a cloud session, so Claude Code should run on that same computer.
- A Roblox account with 2-step verification turned on, old enough to publish and later to cash out (check current age and ID rules).
- Git and a private GitHub repository for the project.

## Decisions for the owner

1. **Concept.** Recommended default: a small tycoon or simulator loop (collect, upgrade, unlock, prestige), because it is the most forgiving genre for a first game. It must be an original theme and name with original art. Do not copy an existing game's name, characters, map or look; borrowed mechanics are fine, borrowed identity is not.
2. **Audience.** Who is it for, and what is the first 60 seconds meant to feel like?
3. **Time.** How many hours a week, for how many weeks? Size the game to fit.

## Phase 0: Set up the workshop

Outcome: the owner edits a file, and the change appears in Studio.

- Create the project with Rojo so all code lives in files under git, not only inside Studio.
- Add a toolchain manager (Rokit or Aftman), a formatter (StyLua), a linter (Selene) and the Luau language server.
- Use Wally for packages.
- If available, connect Roblox's Studio MCP server so Claude can inspect and act inside Studio directly. If it is not available, the owner runs playtests and reports back what they see.
- Write a short `CLAUDE.md` recording the project layout, how to run a playtest, and the rules in "Standards" below.
- Start by checking what is already on the computer (operating system, Studio, git) and install only what is missing, one tool at a time, confirming each works.
- Commit. Confirm a "hello world" script prints in Studio's output.

## Phase 1: The demo

Outcome: a small playable demo the owner tries for themselves, before any major work begins.

This phase is a checkpoint. Nothing in Phase 2 or later starts until the owner has played the demo and said to continue.

- Build only the central loop: do the thing, earn currency, buy one upgrade that makes the thing better. About five minutes of play.
- No saving, menus, shop or polish yet. Placeholder blocks are fine.
- Keep it private. The demo is for the owner and anyone they choose to show, not the public.
- Give the owner simple steps to open and play it in Studio, and on their phone if possible.
- After they play, ask three questions:
  1. Was repeating the main action enjoyable?
  2. What did you want to do next that you couldn't?
  3. Do you want to keep building this idea, change it, or try a different one?
- Act on the answer. Changing or replacing the idea here costs days; changing it after Phase 2 costs weeks. A second or third demo is a good use of time.
- Record the owner's decision and feedback in `PROGRESS.md` before moving on.

## Phase 2: A complete small game

Outcome: a stranger can join, understand it without help, and have 20 to 30 minutes of things to do.

- Saving and loading player data with a proven library (ProfileStore or the current community standard), including session locking.
- A short guided start: the first three actions are shown, not explained in text.
- Progression: several upgrade tiers, unlockable areas, and one long-term goal such as prestige or rebirth.
- A leaderboard and one social reason to play with friends.
- Art and sound: start with Studio's built-in parts, materials and the owner's own creations. If you use Toolbox assets, prefer ones from verified creators and read every script inside them before keeping them; free models are a common source of hidden malicious scripts.
- Sound, simple effects and UI that works on a phone screen. Most Roblox players are on mobile, so test touch controls and small screens throughout.
- A daily reward or similar reason to return tomorrow.

## Phase 3: Make it solid

Outcome: nothing breaks when real players do unexpected things.

- The server decides everything that matters (currency, purchases, progress). The client only asks.
- Validate and rate-limit every remote event.
- Any text a player types that other players can see (pet names, signs, custom chat) must go through Roblox's text filtering. This is a platform requirement.
- Automated tests for the economy and data code. Playtest with several players at once.
- Check performance on a low-end phone profile.
- Balance pass: write the economy numbers in one config file so they are easy to tune.

## Phase 4: Publish and listen

Outcome: the game is public and the owner can read its numbers.

- Complete the experience questionnaire and maturity settings honestly.
- Make an icon and thumbnails that show real gameplay. These drive most of whether someone clicks, so make several and compare them.
- AI image and video tools, Higgsfield among them, are an option for making the icon, thumbnails and promo clips. Mention this to the owner and let them choose. Whatever is used, the images must represent what the game really looks like, and must not use other games' characters or branding.
- Write a clear title and description.
- Publish. Invite a small first group (friends, a Discord or Roblox group) and watch them play without coaching.
- Read Creator Hub analytics weekly. The numbers that matter first:
  - Do players return the next day?
  - How long is an average session?
  - Where in the first five minutes do people leave?
- Fix the biggest drop-off, then measure again. Repeat. This loop is the real work of a successful game.
- Update safely once real players have saved progress. Test every update in a separate private copy of the game first, give saved data a version number, and write a migration whenever its shape changes. An update that wipes or corrupts progress loses players faster than anything else.
- Give players a simple way to report bugs and ideas (the Roblox group or a short in-game prompt), and read it weekly alongside the analytics.

## Phase 5: Earn fairly

Start this once players are coming back, not before.

- Sell things that make the game more fun or save time: game passes for permanent perks, developer products for consumables. Roblox also pays for time spent by Premium subscribers.
- Implement purchases with a correct, idempotent receipt handler that grants the item only after it is saved.
- The audience is young. Keep prices clear, never pressure, and never hide what a purchase gives.
- If any item is random (eggs, crates, spins), follow Roblox's current rules for paid random items, including showing the odds and respecting regional restrictions through the policy service.
- Check the current Robux-to-cash rules (minimum balance, rate, eligibility) on the Developer Exchange page before planning around income.
- Earnings cashed out are income. Before the first cash-out, tell the owner that Roblox asks for tax information and that the money may need to be reported, and suggest they check with a parent or a tax professional. Do not give tax advice yourself.

## Phase 6: Find players

This phase runs alongside Phases 4 and 5 and never fully ends.

- Post short gameplay clips regularly on the platforms where Roblox players are (TikTok, YouTube Shorts, Instagram). Show the most satisfying ten seconds of the game. Real gameplay footage works best; an AI video tool such as Higgsfield can help with intros, trailers and eye-catching edits around it.
- Ship a visible update on a steady rhythm, weekly if possible, and announce each one. Fresh updates bring players back and help discovery.
- Build a home for the community: a Roblox group and, if the owner is old enough and willing to moderate, a Discord.
- Add friend invites and a small reward for playing together.
- Paid ads are an option, not a requirement. Once players are returning the next day, mention to the owner that Roblox's own ads exist, explain in plain words how they work and what a small test would involve, and let them decide. Do not ask about it earlier, and do not plan around it unless they say yes.
- Reach out to small Roblox creators who cover the genre. A single video from the right creator can bring a real wave of players.

## Knowing when to change course

Agree this rule with the owner at launch, and write it in `PROGRESS.md`:

- Give the published game a fixed number of weekly improve-and-measure cycles (six is a reasonable default).
- If next-day return is rising, keep going.
- If it has stayed flat across those cycles despite real changes, that is useful information, not failure. Write down what worked and what didn't, then start a second game with those lessons. It will be built faster and start stronger.

## Standards

- Original work only: name, art, map and characters.
- Follow Roblox Community Standards and monetization policy; when unsure, read the current policy before building the feature.
- All code in git. Small commits with clear messages. Never commit cookies, API keys or tokens.
- Protect the account. Never ask for, read or store the owner's Roblox password or login cookie, and warn them off any tool, plugin or person that asks for either.
- The game is runnable at the end of every session.
- No feature goes in without the owner having played the one before it.
- Demo before commitment: any large new system (a new game mode, trading, a major rework) gets a quick playable version for the owner to try and approve before the full build.

## A realistic rhythm

For someone giving this a few evenings a week:

| Stage | Rough time |
|---|---|
| Phase 0 and the demo | 1 week |
| Phase 2 | 2 to 4 weeks |
| Phase 3 | 1 week |
| Phase 4 onward | ongoing, in weekly cycles |

The first game teaches the most. Many successful Roblox developers got there on their second or third game, built faster each time with what the earlier ones taught them. Finishing and publishing this one is a real win on its own.
