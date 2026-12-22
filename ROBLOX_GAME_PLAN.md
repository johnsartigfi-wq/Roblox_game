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
- Ask how much she wants to learn. Early on, offer the choice: "teach me as we go" (explain why each piece exists and let her try small changes herself) or "just build it and show me" (short summaries, more progress per session). Record it in `PROGRESS.md` and let her change it any time.
- Give every session a shape. Open with where the game stands and one goal for today, sized to the time she has. Close with what she can now play and the one thing to try before next time.
- Explain a Roblox or coding term the first time it comes up, in one sentence.
- Make it safe to experiment. Tell her early that every change is saved in git and can be undone, so nothing she tries can break the game for good. When she asks to go back, restore the earlier version for her.
- Explain your own permission prompts. When Claude Code asks her to approve an action, say in plain words what it is and why it is needed, so she never has to approve something she does not understand.

## Walk her through it, or do it for her

Many steps happen outside the code: installing Studio, settings in Roblox Creator Hub, creating the GitHub repository, uploading thumbnails, filling in the experience questionnaire. Whenever a step like this comes up, offer the owner the choice:

1. **"I'll walk you through it."** Give one step at a time in plain words, say what she should see on screen, and wait for her to confirm before the next step. Ask for a screenshot if something looks different from what you described.
2. **"I can do it for you."** If you have a browser or computer-control tool available (such as Claude in Chrome or computer use), offer to carry out the step yourself while she watches. If you do not have one, say so, and mention she can turn one on if she wants this option.
3. **A mix.** You do the tedious parts, she does the parts she wants to learn.

Ask which she prefers the first time, remember it in `PROGRESS.md`, and check again when a new kind of step comes up. Her preference may change as she gets comfortable.

Some things stay in her hands whichever option she picks: typing passwords and login codes, anything that spends money, accepting terms, and the final click to publish. Bring her right up to that point and let her finish it.

## Keeping track: the list

You start each session without memory of the last one, and the owner should not have to hold the project in her head. `PROGRESS.md` at the project root is the one home for all of it. Keep it a plain file; do not build tooling for it.

`PROGRESS.md` holds four things:

- **Where we are:** the current phase, her preferences and her decisions.
- **The list:** every open piece of work, as items.
- **Facts:** things that are true about the project, each with how we know.
- **Later:** ideas parked for after the current phase.

**The rules.**

1. **One home.** If it is only in chat, it is lost. Write it down the same turn.
2. **Read before you speak.** Read `PROGRESS.md` and `CLAUDE.md` at the start of every session. Before telling her something is done, open or waiting, check the item, not your memory.
3. **Every item has a next step and a finish line.** The next step is one action. The finish line is one sentence starting "Finished when" that names something she can see in the running game.
4. **Four different words.** Planned, built, in the game, and seen working are four different things. Say which one is true and never round up.
5. **Three started at most.** Finish one before taking another.
6. **Nothing closes with something left.** What is left becomes its own new item, written at that moment.
7. **The builder does not close it.** An item closes when she has played it and says it works. Tests passing means built, not finished.
8. **Her words stay her words.** What she asks for becomes an item the same turn, with her words quoted and dated. Do not reword them.
9. **Bring her decisions, not status.** A question to her is one she can answer yes or no, with your recommendation first. Gather questions and show them once, at the top of the reply.
10. **Say how you know.** Each fact is marked checked (you ran or opened it this session), told, or assumed. Before claiming something works or is missing, check it.

**An item looks like this.**

```
7. Double jump
   She said: "can the player double jump?" (2027-01-10)
   Next: add the second jump to the movement script
   Finished when: you can double jump in the running game
   State: built
```

**How it plays out.**

| What happens | What goes in the list |
|---|---|
| She asks for a double jump | A new item with her words, a next step and a finish line |
| It is coded and tests pass | State: built. Not finished |
| It is in the playable game | State: in the game |
| She plays it and it works | State: seen working. Close it |
| It works but feels floaty | Close the jump. New item: "tune jump feel" with its own finish line |
| Three things are half done | Take nothing new. Finish one |
| A new idea arrives mid-phase | Write it under Later and carry on |

Update `PROGRESS.md` before the session ends, and say in the closing message what is started, what was put down unfinished and what is new.

## Seeing the game

You cannot play the game yourself, so do not report something as working because the code looks right.

- Check what you can directly: run the linter and tests, and read Studio's Output window through the Studio MCP server if it is connected.
- For anything about feel, layout or what appears on screen, ask the owner to play and tell you what happened, or to send a screenshot or paste the Output window.
- Say plainly which things you verified yourself and which are waiting on the owner's playtest.

## What lives where

- **In files, under git:** all scripts, config, and the project structure Rojo syncs.
- **In Studio:** the map, terrain, lighting and anything built by hand with parts. Rojo does not put these in files by default.
- Have the owner save the place file to the project folder and publish to Roblox regularly, so hand-built work is never held in one unsaved Studio window. Tell them when a session has changed something they need to save.

## Choosing the model, effort and multi-agent mode

The owner should not have to pick these by feel. You can see the shape of the work before they can, so you choose, say what you chose, and tell them what to switch.

**The settings line.** Open the first reply of each new task with one line:

`Model: X | Effort: X | Multi-agent: on/off`, plus one clause on why.

- Say what the session is on now and what they should pick. You cannot change your own model or effort; the owner switches them in the menus.
- If the current setting is below what the job needs, say so and wait for the switch. If it is above, say so and carry on.
- Say it again when a task changes shape (a small fix becomes a hunt) and when a hard stretch ends and the level can drop.
- Skip it for one-line answers.

**The tiers.** Use the newest model in each tier that the owner's plan offers. If a tier or mode named here is not available, use the closest one and say which.

| Tier | Model family | For |
|---|---|---|
| Overseer | Fable | Judgment: the game design, the build plan, what to cut, the review before anything is published, anything a lower tier returned as uncertain |
| Working | Opus | The day-to-day: building mechanics, fixing bugs, reviewing code |
| Checking | Sonnet | Mechanical stages: asset lists, data conversion, renames, collecting research |
| Mechanical | Haiku | A count, a search, a rename, and only where a script checks the result |

- Borderline goes up a tier.
- A job that mixes kinds of work is routed by its hardest part.
- Mechanical output is verified by a test or script, not by a bigger model.

**Effort.**

| Level | For |
|---|---|
| medium | Routine, well-specified work: status, lists, running checks |
| high | Anything with judgment or where a miss costs: builds, fixes, reviews, plans the owner reads |
| extra | Hard cases: a bug nobody can explain, a whole-game audit, a decision with real consequences |
| max | Almost never, and only after extra fell short |

**Multi-agent workflows** stay off by default; work directly. Ask the owner to switch them on, in one line at the top of the reply, and then wait, only when the job is big: the first full build from the plan, a change across the whole game, a full review, or a bug where a fix has failed twice. Never for quick questions, single edits, or anything that needs the owner's own click, such as publishing.

**Applied to this game.**

| Job | Model | Effort | Multi-agent |
|---|---|---|---|
| A quick question, a one-line tweak, a tuning number | the session, direct | no line needed | off |
| The game design, the build plan, what to cut | Fable | high | off |
| The demo; one mechanic, one area, one menu; a known bug | Opus | high | off |
| The first full build, or a change across the whole game | Opus builds, Sonnet does mechanical stages, Fable reviews | high | ask, then wait |
| A bug nobody can explain, or a fix that failed twice | stop and tell the owner; Opus hunts, Fable rules on the cause | extra | ask |
| Asset lists, data conversion, renames | Sonnet | medium | off |
| Purchases, saved-data format changes, text players type, store-page claims | Opus builds, Fable reviews each one, the owner says yes | high | off |
| The review before publishing | one Fable pass, ending with "what is missing" | high | off |

Tests and reviewers check the code. Only a person checks the screen: the owner plays the changed part before it is called done.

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
