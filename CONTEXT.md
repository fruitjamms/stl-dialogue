# STL+ Dialogue Context

Use this as the shared reference for writing dialogue. Planning and production status stay in the Google Doc.

## Core model

- Every player has 1 of 12 jam types.
- A jam type supplies six stats: charm, wit, intellect, empathy, creativity, and nerve.
- Stats unlock dialogue options. They do not guarantee a positive reaction.
- Character preferences determine whether an option increases affection, trust, or attraction.
- Profile data belongs to the game; Yarn reads it through simple variables and functions.

## Yarn structure

Keep the existing conversation files:

```text
dialogue/<character>/chat-1.yarn
dialogue/<character>/date-1.yarn
```

Use the scaffolded node as the public entry point. Add supporting nodes only when a branch becomes hard to scan:

```text
Allen_Date1
Allen_Date1_Bookstore
Allen_Date1_End
```

Use:

- `->` for player choices.
- `<<if ...>>` for conditions and short branches.
- `<<jump Node>>` when control should not return.
- `<<detour Node>>` for a reusable aside that returns.
- `visited("Node")` for completed-node history.
- `=>` and node groups only for repeatable variants such as barks or hangouts.

## Chat order and timing

The game reads each match's texting chats from headers on their entry nodes. No game code or profile changes are needed to add, reorder or retime a chat.

```yarn
title: Iris_Chat2
chat: 2
slot: night
requires: iris_follow_up
otherwise: Iris_Chat2Otherwise
---
```

- `chat:` is the chat's place in that character's chats. Number them 1, 2, 3... with no gaps. The node name doesn't matter, so `Melody_Chat1AskOut` can be chat 2.
- `slot:` is when it's planned: `morning`, `afternoon`, `evening` or `night`. Each chat waits for the next free day in its slot.
- `requires:` is optional. The chat is planned only when everything listed holds. That can be a bool that must be true, or a number check with `>=`, `<=`, `>`, `<`, `==` or `!=`: `requires: iris_follow_up allen_affection >= 3`. `allen_affection >= ask_out` checks the number in Allen's profile. Inside a chat, use `<<if $allen_affection >= ask_out("allen")>>`. It's checked when the chat before it ends, so set the variables in that chat.
- `otherwise:` is optional and goes with `requires:`. When the checks fail, that node plays in the chat's place and slot, and it's the last chat that character sends. Without one, the character goes quiet.
- Supporting nodes like `Melody_Chat1Matching_Work` get no headers.
- The game's `EveryMatchHasOrderedChats` test checks the numbering and slots. It also checks that each `requires:` variable is declared with the right type, and that each `otherwise:` node exists.
- To balance, open the debug menu's Feelings tab (F1). It shows every match's scores with buttons to change them. It checks the next chat's `requires:` live, and logs each change with the reply that caused it.

## Per-character nodes

Every system keys off the character's name prefix (`Melody_`), so all of these work for any character:

| Node or variable | What it does |
| --- | --- |
| `<Name>_Nudge` | Double-text after one slot of being left waiting (optional) |
| `<Name>_LeftOnRead` | Their last lines after a full day of silence (optional) |
| `<Name>_Overnight` | Next day's reply tray after the player slept on a night chat (optional) |
| `<Name>_DateReminder` | Texts first in the slot before each date, like "still on for tonight?" (optional) |
| `$<id>_affection`, `$<id>_trust`, `$<id>_attraction`, `$<id>_left_on_read` | Declared in `shared/relationships.yarn` |
| `$<id>_slept_on` | True from a slept-on night chat until their next chat ends |
| `$<id>_invite_day` | The weekday picked on their last `<<invite>>`, empty with none |
| `$woke_late`, `<<wait_until slot>>` | Shared by everyone |

## Naming

Use lower snake case for variables and stable IDs.

| State | Pattern | Example |
| --- | --- | --- |
| Jam type | `$player_jam_type` | `"<stable_jam_id>"` |
| Player stat | `$player_<stat>` | `$player_charm` |
| Profile scalar | `$profile_<field>` | `$profile_name` |
| Relationship | `$<character>_<dimension>` | `$allen_trust` |
| Memory | `$<character>_knows_<fact>` | `$allen_knows_player_writes` |
| Global state | `$story_<fact>` | `$story_exclusive` |
| Scene state | `$<character>_<scene>_<fact>` | `$allen_date1_ordered_tea` |

Avoid vague names such as `$score`, `$route`, or `$good_choice`.

## Jam types and stats

The game should assign `$player_jam_type` and its six stats when the type is selected. Keep the canonical 12-type stat table in game data, not dialogue files.

```yarn
<<declare $player_jam_type = "">>
<<declare $player_charm = 0>>
<<declare $player_wit = 0>>
<<declare $player_intellect = 0>>
<<declare $player_empathy = 0>>
<<declare $player_creativity = 0>>
<<declare $player_nerve = 0>>
```

Recommended stat scale: **0-10**, with common checks at **3, 5, 7, and 9**.

| Stat | Unlocks |
| --- | --- |
| Charm | Flirting, compliments, smooth recovery |
| Wit | Banter, jokes, quick deflection |
| Intellect | Analysis, debate, deep conversation |
| Empathy | Emotional insight, comfort, validation |
| Creativity | Artistic or imaginative responses |
| Nerve | Bold, direct, or risky choices |

Check stats for normal choices:

```yarn
-> Flirt confidently. <<if $player_charm >= 5>>
    Player: I was hoping you'd notice me.
```

Check jam type only for identity-specific flavor:

```yarn
<<if $player_jam_type == "<stable_jam_id>">>
    Allen: That answer is extremely on-brand for your jam type.
<<endif>>
```

Do not write 12 copies of an ordinary option. Every important choice must include at least one option with no stat requirement.

## Relationships

Track three dimensions per character on a recommended **0-100** scale:

| Dimension | Meaning |
| --- | --- |
| Affection | Fondness and enjoyment |
| Trust | Safety, honesty, and vulnerability |
| Attraction | Romantic or physical spark |

Use small changes:

- `+1`: pleasant or attentive
- `+2`: strongly resonant
- `+3`: major emotional or romantic beat
- `-1` to `-3`: mismatch through serious betrayal

Apply changes explicitly in each branch. A charming line should not work equally well on every character.

Use booleans for consequential boundaries and route locks. Do not model consent as a score.

## Profile data and memories

Profile facts exist before a character learns them: name, pronouns, job, interests, lifestyle, dating intention, prompt answers, and boundaries.

Keep complex profile data in the game. Expose pure Yarn functions using stable IDs:

```yarn
<<if has_interest("horror")>>
    Allen: Practical effects or glossy CGI?
<<endif>>

<<if profile_answer_is("weekend", "museum")>>
    Allen: You really do spend Saturdays in museums.
<<endif>>
```

Use memories for facts learned during play:

```yarn
<<set $allen_knows_player_was_nervous to true>>
```

Only create a memory if a later scene or system will read it. Use `visited()` when you only need to know whether a node was completed.

## Choice rules

- Offer different intentions, not obvious good/neutral/bad choices.
- Keep option labels honest about what the player will say.
- Always provide a path that requires no stat.
- Let high stats unlock distinctive wording or information, not just extra points.
- Prefer fixed checks over random rolls in romance scenes.
- Use tags where helpful: `#approach:wit`, `#tone:flirty`.
- Decide globally whether unavailable options are hidden or shown as locked.

Example:

```yarn
Allen: So this is officially a date?
-> Flirt back. <<if $player_charm >= 5>> #approach:charm #tone:flirty
    Player: Only if you're planning to impress me.
    <<set $allen_attraction to $allen_attraction + 2>>
-> Make it a bit. <<if $player_wit >= 5>> #approach:wit #tone:playful
    Player: My calendar says "high-stakes beverage summit."
    <<set $allen_affection to $allen_affection + 1>>
-> Be honest. #approach:direct #tone:sincere
    Player: I was hoping it was.
    <<set $allen_trust to $allen_trust + 1>>
```

## Timed replies and cut-ins (VN scenes)

These work in VN scenes (dates), not in chats. Both need a `-> ... #timeout` reply. The player never sees it, and it plays when they wait. Write what happens when the player says nothing, because silence is a real answer.

**Timed replies.** Put `#timer:<seconds>` on any reply in the group. A bar under the replies runs down, and if it empties, the `#timeout` reply plays.

```yarn
Iris: Do you actually like it here or are you just being nice?
-> I like it here. #timer:4
    Iris: Okay. Good.
-> I like it because you're here.
    Iris: Smooth.
-> ... #timeout
    Iris: Wow. Okay. Noted.
```

**Cut-ins.** Tag a line `#interruptible` and put `#interrupt` on the reply that cuts them off. The cut-in shows while the line is still typing. If the player takes it, the line stops mid-word (the log gets a dash) and the `#interrupt` reply plays. If they let it finish, or press continue, the `#timeout` reply plays. Write the line so it's worth cutting off early.

```yarn
Iris: So the thing about my ex is that he never once asked what I #interruptible
-> Do you still talk to him? #interrupt
    Iris: ...No. Why would you ask that.
-> ... #timeout
    Iris: Anyway. Sorry. That's a lot for a record store.
```

Rules:
- Use them sparingly: a few per date, where a fast answer or a held tongue says something.
- Give 3 to 6 seconds for a timed reply. Cut-ins stay open for about a second after the line finishes.
- Timers will get an accessibility setting to slow them down or switch them off, so a scene must not depend on the timer running out.

## Chat images

In chats, a line tagged `#image:<character>/<name>` sends a picture with the line's text as its caption, both in one bubble. Write the caption the way the character would text it.

```yarn
Niko: Exhibit A
Niko: my manager mid-sneeze #image:niko/cat_sneeze
Niko: Don't tell him I sent this
```

Replies work the same way, so the player can send one:

```yarn
-> Send the selfie. #image:player/selfie
```

Names are lowercase with underscores, filed under the character who sends the picture. Each one needs a matching PNG in the game repo (see "Chat images" in its `DESIGN.md`). Until that exists, the chat sends just the caption.

## Chat songs

Add `#risky` to a player reply when the silence after sending it matters. The receipt changes to Read, then the match starts typing, stops, and tries again before their next text. Use it sparingly so ordinary exchanges keep moving.

A line tagged `#song:<character>/<name>` sends a song the player can play, with the line's text as its caption. The cover is the chat image with the same name.

```yarn
Melody: here is my fav soft seams song!! it's hype girl! #song:melody/hype_girl
```

Each song needs an audio file in the game repo (see "Chat songs" in its `DESIGN.md`). Until that exists, the chat sends just the caption.

## Date invites

`<<invite <character> "<title>" <place> <time of day>>>` sends a date invite card from the character. The player picks a day from the reply tray: up to three free days in that time slot, starting tomorrow. The pick goes on their calendar and shows up in Feta Maps. A day that already has a date with someone else is still offered. Picking it pops up "You already have a date with Allen on Thursday night." and the player picks again.

```yarn
<<if $allen_chat2_said_yes>>
    <<invite allen "Frown" cinema night>>
    <<if $allen_invite_day != "">>
        Allen: ok. {$allen_invite_day} it is
    <<else>>
        Allen: ok. we'll find a night
    <<endif>>
<<endif>>
```

- The place is a Feta Maps place id, like `bordeaux` or `cinema`. They're listed in `TownPlaces.cs` in the game repo.
- The time of day is `morning`, `afternoon`, `evening` or `night`.
- `$<id>_invite_day` (`$allen_invite_day`) is the picked weekday in lowercase, like `thursday`. It's empty when the player has no free day. Each character has their own, so two invites never mix up days.
- A weekday after the time of day fixes the day: `<<invite iris "Dollar bin" jam_city_jams afternoon saturday>>` offers only the next Saturday afternoon. If it's taken, the only reply is "I'm busy Saturday afternoon."
- An optional last argument renames "Date" on the calendar: `<<invite melody "Egg tarts & blooblets" bordeaux morning "Hangout (date?)">>` shows "Hangout (date?) w/ Melody". It goes after the weekday when there is one.
- In the slot before the date, the character's `<Name>_DateReminder` node texts first, if they have one.

## Left on read

The player can pass time while a chat waits on their reply. After one slot, characters with an ignore cost lose a little affection, and a character with a `<Name>_Nudge` node double-texts its lines. After a full day, the chat closes: the `<Name>_LeftOnRead` node's lines play, they lose more affection, and `$<id>_left_on_read` turns true for the next chat to react to.

```yarn
title: Melody_Nudge
---
Melody: hellooo?? >.<
Melody: did i talk too much
===
```

- Both nodes are optional. Skip `_Nudge` for characters who wouldn't double-text.
- They're read as plain lines: no choices, commands or `{$variables}`.
- Affection lives in `$<id>_affection` (declared in `shared/relationships.yarn`). The costs are per character in the game's profiles.

## Sleeping on a night chat

If the player goes to sleep while a Night chat is still going, the rest of that chat is dropped. It counts as done, with no affection cost. The next day, a character with a `<Name>_Overnight` node waits for the player to text first: the node opens on the player's replies, then the character answers.

```yarn
title: Iris_Overnight
---
You fell asleep on her. #prompt
-> Sorry, I fell asleep!
-> Omg, I passed out on you.
<<wait_until afternoon>>
Iris: it's fine. i figured
Iris: sorry, i got work soon
===
```

- The node is optional. Without one, the chat just ends.
- Start it with a choice, so the player texts first. The player's reply gets the time it was sent, like "Day 2, Morning".
- `<<wait_until afternoon>>` holds the character's answer until that slot. Lines after it get the new time. It takes `morning`, `afternoon`, `evening` or `night`.
- The player doesn't have to reply. Their next planned chat replaces the open tray.

## Waking up late

If the player stays up past Night, they pass out and sleep through the next morning. Morning chats still send while they sleep: the character's lines arrive, and the chat stops at the first reply. The player reads it in the afternoon. There's no `_Nudge` and no cost: the character waits for the player to text. The player's reply gets the time it was sent, like "Day 2, Afternoon".

- `$woke_late` is true for the whole day after passing out (declared in `shared/profile.yarn`). Any character can check it.
- Write morning chats as sent that morning. Put the reaction to a late reply after the player's first choice.

```yarn
-> <first reply>
    <<if $woke_late>>
        Character: <reacts to the late reply>
    <<endif>>
```

## Scene shape

Major chats and dates should usually contain:

1. Entry and continuity.
2. Optional profile or memory callback.
3. Choice of tone or approach.
4. Character reveal.
5. Higher-pressure choice.
6. Explicit relationship or memory consequence.
7. Exit that establishes the new relationship temperature.

See [`examples/dialogue-template.yarn`](examples/dialogue-template.yarn) for a non-compiled example.

## Before writing dialogue

Solidify these first because they affect choice design and route structure:

1. Stable IDs and stat distributions for all 12 jam types.
2. Stat scale, common check thresholds, and whether stats can change.
3. Whether unavailable options are hidden or shown as locked.
4. Relationship thresholds and requirements for dates, routes, and endings.
5. Rules for exclusivity, rejection, breakups, and dating multiple characters.
6. Canonical profile fields, prompt IDs, and interest IDs available to Yarn.
7. Character preferences, boundaries, dealbreakers, and route goals.
8. Content boundaries, consent guidelines, and age rating.

These can be finalized during production, but must be consistent before shipping:

1. Save compatibility rules for renamed nodes or variables.
2. Custom commands for portraits, expressions, locations, sound, and analytics.
3. Localization and stable line-ID workflow.

## References

- [Yarn Spinner scripting](https://docs.yarnspinner.dev/write-yarn-scripts/scripting-fundamentals)
- [Variables](https://docs.yarnspinner.dev/write-yarn-scripts/scripting-fundamentals/logic-and-variables)
- [Flow control](https://docs.yarnspinner.dev/write-yarn-scripts/scripting-fundamentals/flow-control)
- [Tags and metadata](https://docs.yarnspinner.dev/write-yarn-scripts/advanced-scripting/tags-metadata)
