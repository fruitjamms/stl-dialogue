# STL dialogue notes

Cheat sheet for writing yarn. Planning lives in the Google Doc.

## Files and nodes

One file per scene: `dialogue/<character>/chat-1.yarn`, `date-1.yarn`, etc. The entry node is `Allen_Date1`. Split off helper nodes (`Allen_Date1_Bookstore`) only when a branch gets hard to read.

`->` choices, `<<if>>` short branches, `<<jump>>` no return, `<<detour>>` returns, `visited("Node")` for history, `=>` node groups only for repeatable stuff (barks, hangouts).

## Chat headers

The game plans chats from the entry node's headers:

```yarn
title: Iris_Chat2
chat: 2
slot: night
requires: iris_follow_up iris_affection >= ask_out
otherwise: Iris_Chat2Otherwise
---
```

- `chat:` order, 1, 2, 3 with no gaps. Node name doesn't matter.
- `slot:` morning, afternoon, evening or night. Waits for the next free day in that slot.
- `requires:` optional. Bools and number checks. `ask_out` means that character's ask-out number. In yarn it's `ask_out("iris")`.
- `otherwise:` plays instead when `requires:` fails, and it's their last chat. Without it they go quiet.
- Helper nodes get no headers. The `EveryMatchHasOrderedChats` test checks all this.
- F1 > Feelings tab shows scores, lets you bump them, and checks the next `requires:` live.

## Optional nodes per character

- `<Name>_Nudge`: double text after one ignored slot. Plain lines only. Skip it for anyone who wouldn't double text.
- `<Name>_LeftOnRead`: last lines after a full day ignored. Plain lines only. Sets `$<id>_left_on_read`.
- `<Name>_Reopen`: after a chat closes on read, the player can text first until the next chat. Open on a `#prompt` and choices. Usually `<<if $iris_affection >= reopen_at("iris")>>`. Set `$<id>_left_on_read` back to false if they make up.
- `<Name>_Overnight`: next day after the player fell asleep on a night chat. Open on a choice so the player texts first. `<<wait_until afternoon>>` holds the reply.
- `<Name>_DateReminder`: texts first in the slot before a date.

## Ambient chats

Little extra chats that don't take a slot or count as a chat:

```yarn
title: Iris_Ambient01_Solder
ambient: morning
after_chat: 1
before_chat: 3
requires: iris_follow_up
---
```

- Each plays once per save. One per character per slot max, in title order, so number them.
- Planned chats, overnights and reminders go first. Ignoring one costs nothing.
- Odds per slot are `ambientChance` + `ambientPerAffection` × affection, set in their profile.
- Use real interest IDs (`gaming`, `vinyl`, `cinema`...).

## Variables

lower_snake_case.

- `$player_<stat>`, `$player_jam_type`, `$profile_<field>`
- `$<id>_affection`, `_trust`, `_attraction`, `_left_on_read`, `_slept_on`, `_invite_day`, `_reaction`, `_mood` (all in `shared/relationships.yarn`)
- memories: `$<id>_knows_<fact>`, like `$allen_knows_player_writes`
- scene state: `$<id>_<scene>_<fact>`, like `$allen_date1_ordered_tea`
- `$woke_late`: player passed out and missed the morning. React after their first reply.
- their profile pic: `$profile_hair_color`, `$profile_eye_color`, `$profile_accessory`, `$profile_glasses`, `$profile_facial_hair`. They can change it any time, so don't treat it as permanent.

Only make a memory if something later reads it. Otherwise use `visited()`.

## Stats and choices

Six stats, 0 to 10, checks usually at 3, 5, 7, 9: charm, wit, intellect, empathy, creativity, nerve. Stats unlock options. Whether it lands depends on who you're talking to.

- every choice needs one option with no stat check
- options should be different stances (deflect, push back, ask back, tease), not three ways to say yes
- label says what the player actually says
- check jam type only for flavor, never 12 copies of a line
- bumps: +1 nice, +2 really lands, +3 big moment, -1 to -3 for misses. Set them in each branch.
- consent and boundaries are bools, not scores

## Chat stuff

- `#image:niko/cat_sneeze` sends a picture, line text is the caption. Works on player replies too.
- `#song:melody/hype_girl` sends a playable song. Cover is the image with the same name.
- Missing art or audio just sends the caption.
- `<<invite allen "Frown" cinema night>>` sends a date card. Add a weekday to lock the day, and a last string to rename "Date" on the calendar. The pick lands in `$allen_invite_day`, empty if no day was free. Places are in `TownPlaces.cs`.
- `#react:<emote>` on their line reacts to the player's last message. `<<react_to key emote>>` hits one tagged `#remember:key`.

## Timing

Typing time scales with length, their typing rate and their mood. A short bubble right after their own types faster. Eager people reply faster as affection goes up. Nonchalant people slow down. Waits wobble a bit so nothing feels timed.

Only tag moments that matter:

- `#risky` (player reply): Read, long silence, they start typing, stop, try again. `#hesitate:<s>` sets the silence.
- `#typo:<word>`: might misspell that word, rolled against their typo chance. They fix it their own way. `#typo_as:<text>` picks the misspelling. Only on words where a typo can't change the meaning.
- `#typing_pause:<s>`: start typing, stop, then send.
- `#unsent`: they type, then never send.
- `#unsend:<s>`: sends, then they take it back.
- `#read_after:<s>` (player reply): delay before Read.
- `#reply_to:key` quotes a player message tagged `#remember:key`.
- `#if_quiet:<s>` hidden reply that fires if the player just stares. `#silent` picks a reply without sending a bubble.
- `<<edit "text">>`, `<<unsend>>` change their last bubble.
- `<<idle_text <s> "text">>`, `<<idle_typing <s> <dur>>>`, `<<double_text "text" flag <s>>>` for waiting games.

- `#eager` (their line): no wait after Read, types fast, skips the `#risky` retry. Best on a nonchalant person's slip.
- `#hesitant` (their line): typing dots for ages, then something short.
- `#followup` (their lines right before replies): held back. If the player ignores the slot, these go out instead of `_Nudge`. If no replies come after, they just send. Nonchalant people never send them.

## Dates and calls

- `#timer:<s>` on a reply (3 to 6 s) plus a hidden `-> ... #timeout` reply for saying nothing.
- `#interruptible` on their line plus `#interrupt` on a reply lets the player cut them off.
- A few per scene max. Timers can be turned off, so the scene has to work without them.

Facejam calls play `<Name>_FacejamCall1`, or `<Name>_FacejamTest` if that's empty. Normal caps and punctuation.

- `<<cam tilt>>`, `drop`, `close`, `far`, `shake`, `steady` reframe them. `<<cam freeze>>` / `<<cam resume>>` fake a bad connection.
- `#funny` makes the player's cam do a :3.
- `<<text_from_call "msg">>` sends them a text mid call. Check `$facejam_opened_text` after.
- Hang up and `<Name>_FacejamCallBack` rings back. Decline that and `<Name>_FacejamDeclined` lines come in as texts.

## Voices

Typing rate and reply style live in `DatingProfiles.asset`. Keep this list in sync.

Chats are short bubbles. Dates and calls can be full sentences.

**Melody** (eager, 0.78, fixes typos with *word)
lowercase, caps for volume. "!!" everywhere, flat period for deadpan. u, ur, rn, sm, tmrw, lil, fav. stretches words (hiii). kaomoji ^_^ >.< T_T, no emoji. 2 or 3 bubbles at a time. streamer slang slips out and she never notices. no swearing, never says she's nervous.

**Niko** (eager, 0.9, leaves typos)
Capital first letter, no final period. "Ok. Noted" two-fragment bubbles. u, ur, n, cus, tho, Ok not Okay. caps for emphasis, "WHAT?!?!". no emoji. runs the chat like a job interview.

**Iris** (nonchalant, 0.86, edits typos quietly)
all lowercase. "frag. frag". deadpan questions skip the "?". basically no "!". full "you" and "okay". drops the subject ("got class at nine"). one-word replies a lot. never explains herself.

**Allen** (nonchalant, 1.18, unsends typos)
all lowercase. full "you" and "are". keeps apostrophes. a ".." bubble before he admits something. final period means deadpan. only emoticon is :-). "mm" to start soft. haha, never lol. never explains his jokes.

**Ben, Cher, Milli** (eager) and **Jet, Oliver, Stella, Taso, Thea** (nonchalant): not written yet. Add their voice here first.

## Rules of thumb

- show it, don't have them say it
- the world is ending. hint, don't say it
- every variable a choice sets should come back later
- sincere over clever
