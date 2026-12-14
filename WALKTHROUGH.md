# Project walkthrough: from brief to Side Quest

The whole project from beginning to end, in order, with a link to the evidence for every step. It's written as the starting point for a case study. Last checked against the repo on **Dec 12, 2026**.

**Final product:** [Side Quest](https://sqku.pages.dev), live at **https://sqku.pages.dev**. Code: [`Side_Quest/`](Side_Quest/).

> **For anyone (or any AI session) writing from this:** every fact here comes from a file in this repo, linked next to it. Don't add numbers, quotes or results that aren't in those files. The things the repo *doesn't* record are listed under [Gaps to fill in](#gaps-to-fill-in-before-publishing) at the end. Ask Loudon about those instead of guessing.

---

## At a glance

| | |
| --- | --- |
| **Course** | IXD415 Emerging Tech, Project 2 ("Bring People Together"), University of Kansas. Five weeks, ten sessions. |
| **Team** | Group 3: Cami (@Camipewe), Loudon (@nokeslg), Madi (@lock-madi) |
| **Dates** | Nov 2 to Dec 9, 2026 (final review in class on Dec 9) |
| **The brief** | Design something that gets real people using a product together, live, online and ideally in real life. Test with real people every week, reach at least 100 people, and have 5 people interacting live at the same time. Include basic safety guardrails. Full brief: [README.md](README.md#the-brief-in-short). |
| **What we made** | **Side Quest**, a phone web app that helps college students meet new friends in small groups (3 to 5 people) at public spots on campus, right now or later in the week. You take a short personality quiz, then join a group, start one, Spin for one, or get matched into a random one. |
| **Who it's for** | College students who want friends but find the first step hard: small talk, reaching out, busy schedules, or not wanting to meet one stranger alone. ([Side_Quest/PRODUCT.md](Side_Quest/PRODUCT.md)) |
| **People reached** | **154**, past the goal of 100: 26 testers counted by hand in Weeks 2–3, plus 128 unique visitors on Plausible from Week 4 on ([numbers.md](numbers.md)). Most live at once: **16**, in the Dec 9 final review, past the goal of 5. |
| **How it evolved** | Interviews → 3 separate concepts → Open Seat V1 → V2 (live online) → V3 (quiz and comfort settings) → Madi's V4 → renamed **Side Quest** with new branding and mascots → tested over Thanksgiving → final review. |

## Timeline

| When | What happened | Who | Evidence |
| --- | --- | --- | --- |
| Mon Nov 2 | Got the brief and our group, set up the repo | All | [README.md](README.md), [todo.md](todo.md) |
| Week 1 (by Wed Nov 4) | 3 interviews each, 3 multiplayer products each | All | [notes/Loudon_3Interviews_Notes.md](notes/Loudon_3Interviews_Notes.md), [Cami/cami.md](Cami/cami.md), [Madi/madi.md](Madi/madi.md), [audit.md](audit.md) |
| Wed Nov 4 | Sketching in class | All | [Loudon/Loudon_Class_Sketches.md](Loudon/Loudon_Class_Sketches.md), [Cami/cami.md](Cami/cami.md#sketches-and-concepts) |
| Nov 7–9 | Three first concepts, each tested with real people | Each of us | Cami: [Cami/cami.md](Cami/cami.md#first-concept-and-user-testing). Madi: [Madi/madi.md](Madi/madi.md#first-concept-and-user-testing-the-skim). Loudon: [notes/Loudon_V1_User_Testing_Notes.md](notes/Loudon_V1_User_Testing_Notes.md) |
| Wed Nov 11 | Multiplayer proofs of concept, live online | Each of us | Cami: [Cami/multiplayer-poc](Cami/multiplayer-poc/). Madi: [Madi/tablemates](Madi/tablemates/). Loudon: [Loudon/Open_Seat_V2](Loudon/Open_Seat_V2/) |
| Nov 13–16 | Testing Open Seat with groups of people | All | [Madi/logs/mon-nov16.md](Madi/logs/mon-nov16.md), [Cami/user-testing.md](Cami/user-testing.md), [Loudon/2026-11-16_Open_Seat_V3_Testing.md](Loudon/2026-11-16_Open_Seat_V3_Testing.md) |
| Sat Nov 14 / Mon Nov 16 | Open Seat V3 built (Nov 14), then tested with 5 people (Nov 16) | Loudon | [Loudon/Open_Seat_V3](Loudon/Open_Seat_V3/), [testing write-up](Loudon/2026-11-16_Open_Seat_V3_Testing.md) |
| Mon Nov 16 | Safety: threats and trade-offs written up | Madi, Loudon | [threats.md](threats.md) |
| Nov 16–18 | Madi's V4 (fixes from testing, plus branding) | Madi | [Madi/logs/wed-nov18.md](Madi/logs/wed-nov18.md) |
| Nov 17–23 | 5 visual directions, then the team picks Madi's V4 as the base | Loudon, team | [Loudon/Visual_Iterations](Loudon/Visual_Iterations/) |
| Mon Nov 23 | Short link sqku.pages.dev and Plausible analytics | Loudon | [log.md](log.md), [analytics/](analytics/) |
| Wed Nov 25 | V4 renamed **Side Quest** and moved to a shared folder | Madi | [Side_Quest/](Side_Quest/) |
| Nov 23–29 | Thanksgiving break testing with family and friends | All | [Madi/logs/week-nov30.md](Madi/logs/week-nov30.md), [Cami/user-testing.md](Cami/user-testing.md#thanksgiving-break-user-testing), [Loudon/11-30 Thanksgiving Break Testing.md](<Loudon/11-30 Thanksgiving Break Testing.md>) |
| Mon Nov 30 | All 6 mascots done, big round of changes from break feedback, 59 unique visitors | All | [Madi/logs/week-nov30.md](Madi/logs/week-nov30.md), [analytics/Plausible 11.30 Update.png](<analytics/Plausible 11.30 Update.png>) |
| Dec 1–2 | Remote testing version, new title screen, tested at lunch | Madi, Loudon | git history, [photo](Loudon/images/2026-12-02-testing-side-quest.webp) |
| Wed Dec 9 | Final review: tested live in class with **16 people on at once**, our peak | All | [numbers.md](numbers.md) (evidence still to be added) |

---

## 1. Research (Week 1)

### Interviews

Each of us interviewed people about how they make and keep friends, and what gets in the way. Loudon and Madi finished 3 interviews each. [todo.md](todo.md) has Cami at 0 of 3, but [Cami/cami.md](Cami/cami.md) has write-ups of 3 interviews, so the todo list is just out of date.

What came up again and again:

- **Real friendships happen in person. Online is the on-ramp.** ([Loudon's notes](notes/Loudon_3Interviews_Notes.md))
- **A shared activity breaks the ice better than conversation.** A card game, jamming at a festival, swapping TikToks.
- **Fear of being perceived is the big barrier for our age group.** "Nonchalant" culture, anxiety, growing up documented online.
- **Joining an existing group is hard unless you're clearly invited.** Jonah said it's hard to join "a pre established thing" unless "they make it clear that you're invited."
- **Groups make meeting people easier than one-on-one, and small talk beats silence.** ([Cami's patterns](Cami/cami.md#patterns-across-all-three))
- **Schedules are the main barrier.** Kids, work and school. (Cami, Madi)
- **Safety matters for in-person meetups.** Meet in public first. (Loudon's interview 3)

The best direct quote (Eliana and Lizzy): *"if you're only connecting with somebody in class, it's not really gonna go anywhere."*

### Multiplayer audit

Each of us used three multiplayer products and noted what told us other people were there ([audit.md](audit.md)):

- **Cami:** RealTV Fantasy, Duolingo, Kahoot
- **Loudon:** Spotify listening activity and Jam, the Transit bus app, Slack reactions ([Loudon/Loudon_Multiplayer_Audit.md](Loudon/Loudon_Multiplayer_Audit.md), with screenshots)
- **Madi:** Microsoft Teams, Roblox, Canva

## 2. Sketches (Wed Nov 4)

- Loudon: 10 sketches on 2 pages, with sketches 4 and 8 starred ([Loudon/Loudon_Class_Sketches.md](Loudon/Loudon_Class_Sketches.md)).
- Cami: 4 pages of sketches ([Cami/cami.md](Cami/cami.md#sketches-and-concepts)).

## 3. Three first concepts (Nov 7–9)

We each built a rough prototype of a different idea and tested it with real people.

| Concept | By | What it was | What testing showed |
| --- | --- | --- | --- |
| **Same Brain + Who's Most Likely** | Cami | A party game: answer questions as a group, guess who picked whom. Play against bots or pass the phone. | Too much going on. Players didn't get that they were competing, and didn't notice the timer, so there was no urgency. ([Cami/cami.md](Cami/cami.md#user-feedback)) |
| **The Skim** | Madi | A Jackbox-style mob party game on everyone's phones: 4 minigames, secret "rats," and voting. | The Getaway Car minigame was the favorite ("This is really fun"), but everything moved too fast to read roles, and the RAT! button confused people. ([Madi/madi.md](Madi/madi.md#user-feedback)) |
| **Open Seat V1** | Loudon | A live app for finding someone to have lunch or study with on campus. Open a seat, join a table, Spin, or get a random group. | 5 testers, one at a time. Easy to use, emojis as anonymous profiles were liked, and one tester said it made meeting people "a game of sorts." But testing alone, there was no one to match with. ([notes](notes/Loudon_V1_User_Testing_Notes.md)) |

**Open Seat V1 findings that shaped everything after** ([notes/Loudon_V1_User_Testing_Notes.md](notes/Loudon_V1_User_Testing_Notes.md)):

- A woman tester said she wouldn't feel comfortable or safe if she were randomly put in a group of all men. **This led to comfort settings.**
- Testers asked how they'd actually find the other person. **This led to "how to find me" notes, floors and "Look for:".**
- One asked whether group searching would time out. **This led to the 2-minute countdown.**
- "I'm here" and the Lunch/Study switch weren't obvious to everyone.

From Week 2 on, the whole team worked on the Open Seat idea: Madi's Tablemates is also a lunch/study lobby, and Cami tested Open Seat in Week 3. The repo doesn't record *why* the team chose it over the two party games (see [Gaps](#gaps-to-fill-in-before-publishing)).

## 4. Multiplayer proofs of concept (Wed Nov 11)

The assignment was to get something live that several people can use at once. All three are still online.

- **Cami: shared sticker board.** Everyone on the link sees each other's cursors and drops stickers together. https://group3-test-room.cami-ixd.workers.dev ([Cami/multiplayer-poc](Cami/multiplayer-poc/))
- **Madi: Tablemates.** A live lobby that groups people who are open to each other for lunch or study, with check-ins. Later versions added hobby lobbies, group chat, weekend plans and a mock meetup map. https://tablemates.madi-ixd-bpt.workers.dev ([Madi/logs/week-2_due-wednesday-november-11.md](Madi/logs/week-2_due-wednesday-november-11.md))
- **Loudon: Open Seat V2.** V1 moved onto PartyServer on Cloudflare, so anyone on any network joins the same live lobby. "Open a seat" became **Start a group** (up to 5), with a "Here now" list. The open lobby chat was tried and then removed. https://open-seat.loudonnokes.workers.dev ([Loudon/Open_Seat_V2](Loudon/Open_Seat_V2/))

## 5. Testing with groups (Nov 13–16)

- **Madi, Fri Nov 13 and Sun Nov 15** ([Madi/logs/mon-nov16.md](Madi/logs/mon-nov16.md), with photos and 2 screen recordings in `Madi/images/`):
  - Liked: "by the windows, green backpack" notes, picking a study topic, and staying anonymous. One tester said it feels different from just texting with strangers.
  - Would they use it? Mixed. One said no, they'd rather eat alone or just walk up to someone. One would use it only if their friends did. One would be more likely to if she could meet only girls her age.
  - Asked for: gender and class-year filters, off-campus plans and errands, smaller groups, less waiting, and fixed location lists.
- **Cami, two sessions** ([Cami/user-testing.md](Cami/user-testing.md)): the countdown set clear expectations, but there was nothing to do while waiting, Spin wasn't accurate, and groups formed with no "Join this" step. Takeaways: preview the group before joining, add alerts, and hide full groups.
- **Loudon, Mon Nov 16: Open Seat V3** ([write-up](Loudon/2026-11-16_Open_Seat_V3_Testing.md), screen recordings of [user 1](Loudon/recordings/2026-11-16_user1_phone.mp4) and [user 2](Loudon/recordings/2026-11-16_user2_laptop.mov)). V3 added a **personality quiz** (friend types like The Sunshine and The Quiet One) and **comfort settings** for who you're OK sitting with. 5 testers, **4 in one group at the same time**, all chatting.
  - **A bug, caught on video:** a group disappeared about 3 seconds after user 2 joined and sent "Coming."
  - **Comfort matching worked but was invisible.** A tester who chose "women and nonbinary only" couldn't find the group and didn't know why.
  - **The comfort question didn't fit everyone.** A man was offered "up to 3 men."
  - **The nonbinary option worked.** A genderfluid tester could see and join both groups.
  - **No selected state**, so you couldn't tell what anyone tapped in the recordings.

**Safety write-up** ([threats.md](threats.md)): because the app puts strangers at the same table in real life, the biggest risk is someone feeling unsafe at a meetup, not something breaking online. We protect against unsafe places (public spots only), feeling unsafe with who's there (comfort settings), outing people (gender stays private), harassment, and being stuck (every group has an end time). We knowingly allowed trade-offs like no real verification and prototype-level accounts, and explain why.

**Numbers after Week 3** ([numbers.md](numbers.md)): 26 testers, and the most people live at once was 4.

## 6. Madi's V4 (Nov 16–18)

Madi copied V3 and worked through the testing feedback ([Madi/logs/wed-nov18.md](Madi/logs/wed-nov18.md), screenshots in `Madi/images/v4/`). Highlights from [Side_Quest/README.md](Side_Quest/README.md#whats-new-in-v4):

- **Looks and works like a phone app**, with tabs, a ＋ "Meet up" button and chat bubbles.
- **Typed-in places are checked.** Only verified public places are allowed, and dorm rooms, homes and addresses are turned away.
- **Floor picker** in "How to find you."
- **More than lunch and study:** Food, Study, Hang out and Events.
- **Plans for later** in the week, with a group chat before they happen.
- **Groups of 3 to 5,** so nobody meets one-on-one.
- **A neutral comfort question** everyone can answer: "Anyone," "A mix, as long as I'm not the only one of my gender," or "Only people of my gender."
- **Countdown ring** while a random group forms.
- **KU email and student ID verification** (a prototype only; nothing is actually checked).
- **Quiz answers stay highlighted**, fixing V3's missing selected state.
- **New look:** black background with lime and pink, and Madi's first mascots.

## 7. Picking a look (Nov 17–23)

- Loudon made **5 visual directions** from a mood board: Late-Night Poster, Pixel Dream, Better Together, Brunch Club and Soft Hello ([Loudon/Visual_Iterations](Loudon/Visual_Iterations/)).
- **Nov 23 decision:** the team went with **Madi's V4 as the base** and mixed in pieces from the directions ([README update](Loudon/Visual_Iterations/README.md)).
- **Mascots:** Madi drew a hand-made mascot for each friend type. All 6 were done by Nov 30: The Sunshine, The Quiet One, The Foodie, The Study Buddy, The Adventurer and The Easygoing (`Madi/images/Mascots/`, `Side_Quest/public/mascots/`).
- On Nov 30, Loudon tried Londrina Solid for headlines and matched the home screen to the team's Nov 30 Figma treatment (git history).

## 8. Side Quest (from Nov 25)

- **Nov 23:** the app got the short link **sqku.pages.dev**, and Plausible analytics started counting visitors ([log.md](log.md), [analytics/](analytics/)).
- **Nov 25:** V4 was renamed **Side Quest** and moved to a shared folder, [`Side_Quest/`](Side_Quest/), so anyone on the team can update and publish it.

### Thanksgiving break testing (Nov 23–29)

- **Madi:** 5 people tested it, and she shared the link with 8 family members. She also made a practice version with pretend people for testers who don't know each other ([Madi/logs/week-nov30.md](Madi/logs/week-nov30.md)).
  - One tester was very anxious about making friends, which is exactly who Side Quest is for. The hard part for her is walking up to strangers.
  - One tester said from the start she'd never use it. She'd rather go up to people on her own.
- **Cami:** family and friends ages 11 to 65, including a group of three ages 11, 15 and 18. Older users thought **the quiz was the whole app**, and many weren't sure where to tap next ([Cami/user-testing.md](Cami/user-testing.md#thanksgiving-break-user-testing)).
- **Loudon:** tested people of all ages for accessibility and readability, and sent the link out widely ([Loudon/11-30 Thanksgiving Break Testing.md](<Loudon/11-30 Thanksgiving Break Testing.md>)).
- **Plausible on Nov 30:** **59 unique visitors**, 67 visits, 180 pageviews, average visit 2 min ([screenshot](<analytics/Plausible 11.30 Update.png>)). By the end of the project Plausible showed **128 unique visitors**, which brought the team total to **154 people reached** ([numbers.md](numbers.md)).

### What changed because of it (Nov 30)

From [Madi/logs/week-nov30.md](Madi/logs/week-nov30.md) and the git history:

- **Spin shows the group first**, with "Join this group" or "Spin again," instead of dropping you into strangers. (From Cami's and Madi's testing.)
- **"Look for:" notes** from everyone in a group, and **quick messages** like "On my way" and "Running 5 min late."
- **"It's quiet right now."** When nobody's on, Home offers "Invite a friend" or **practice mode** with pretend people.
- **Block or report** anyone in your group, and **"Ask us to add this place."**
- **"Not quite you?"** lets you switch friend types after the quiz.
- **Alerts** when someone joins or messages while the app is in the background.
- **Groups and plans that don't fit your comfort settings are hidden** instead of shown as "Not a match."
- **Groups tab** lists open groups with filters. The tabs are now Home, Groups, ＋ (Meet up), Plans and Profile.
- **Drawn icons** instead of emojis, plus a hand-made style taken from the mascots.

### Dec 1–2

- **Dec 1–2 (Madi):** remote testing version, a new title screen, and modes swapped for class (git history).
- **Dec 2 (Loudon):** tested Side Quest at lunch ([photo](Loudon/images/2026-12-02-testing-side-quest.webp)). A tester wanted time to think and review his quiz answers, so the same day **picking an answer stopped jumping ahead**, and Next moves you on (commit `abd582e`).

## 9. Final review (Wed Dec 9)

- Side Quest was tested live in class at the final review, with **16 people using it at the same time** — more than three times the brief's requirement of 5, and our peak for the project ([numbers.md](numbers.md)).
- Before class, a fix went live so **5-person group cards show every person**. Before, one seat was cut off (commit `9ae8459`).
- What people said and how the session went isn't written up yet, and the 16 has no recording or screenshot linked to it (see [Gaps](#gaps-to-fill-in-before-publishing)).

---

## The final product

**Try it:** https://sqku.pages.dev. It works best on a phone. On a laptop it shows inside a phone frame. If nobody else is on, choose **practice mode** to try it with pretend people.

How it works:

1. **Take the quiz.** It gives you a friend type with its own mascot, up to 6 interests, and private preferences: comfort setting, food needs, budget and accessibility.
2. **Find a group** on Home or the Groups tab. Each card shows the spot, time left, the host's mascot, who's in, open seats and what you have in common.
3. **Or tap ＋ to meet up:** start a group now, Spin (see the group, then join or spin again), get a random group (2-minute countdown), or post a plan for later.
4. **Meet in person.** Groups are 3 to 5 people at verified public spots. Everyone adds a "Look for:" note, chats, and taps "I'm here" on arrival.
5. **Stay safe.** Gender and comfort settings stay private, you only see groups that fit you, every group ends on its own, and you can block or report anyone.

**How it's built:** one HTML file for every screen ([Side_Quest/public/index.html](Side_Quest/public/index.html)) and one server file for groups, chat and matching ([Side_Quest/src/server.js](Side_Quest/src/server.js)). It runs on Cloudflare with PartyServer, in one live room everyone shares. Groups live in memory and reset when the server restarts. A board of 29 screens from Nov 30 is in [Side_Quest/side-quest-screens.html](Side_Quest/side-quest-screens.html).

**Not real yet** (from [Side_Quest/PRODUCT.md](Side_Quest/PRODUCT.md)): KU email and ID verification don't actually check anything, and the public-place check uses a fixed list, not a maps service.

## Every version, all still live

| Version | Link | Code |
| --- | --- | --- |
| Open Seat V1 | Ran only on a laptop (not deployed) | [Loudon/Open_Seat_V1](Loudon/Open_Seat_V1/) |
| Cami's sticker board | https://group3-test-room.cami-ixd.workers.dev | [Cami/multiplayer-poc](Cami/multiplayer-poc/) |
| Madi's Tablemates | https://tablemates.madi-ixd-bpt.workers.dev | [Madi/tablemates](Madi/tablemates/) |
| Open Seat V2 | https://open-seat.loudonnokes.workers.dev | [Loudon/Open_Seat_V2](Loudon/Open_Seat_V2/) |
| Open Seat V3 | https://open-seat-v3.loudonnokes.workers.dev | [Loudon/Open_Seat_V3](Loudon/Open_Seat_V3/) |
| Madi's V4 | https://open-seat-madi-v4.madi-ixd-bpt.workers.dev | Became `Side_Quest/` |
| **Side Quest (final)** | **https://sqku.pages.dev** | [Side_Quest/](Side_Quest/) |

## Evidence for a case study

- **Photos:** Madi's testing on Nov 13 and Nov 15 (`Madi/images/Friday-13th.png`, `Friday-13th-2.png`, `Sunday-15th.JPG`), and Loudon's Dec 2 lunch test (`Loudon/images/2026-12-02-testing-side-quest.webp`).
- **Videos:**
  - Loudon's V3 testing on Nov 16 (`Loudon/recordings/`; user 2's recording shows the disappearing-group bug at about 0:52–0:56)
  - Madi's Nov 13 sessions (`Madi/images/*.mov`)
  - Madi's reel (`Madi/side-quest-reel.mp4`)
  - Cami's reel (`Cami/reel.MOV`)
- **Screenshots:**
  - Research apps (`Loudon/images/`)
  - The Skim (`Madi/images/skim-*.png`)
  - Cami's prototype (`Cami/images/`)
  - V4 (`Madi/images/v4/`)
  - Visual directions (`Loudon/Visual_Iterations/screenshots/`)
- **Analytics:** [Nov 23, first visitor](analytics/2026-11-23_plausible_analytics.webp) and [Nov 30, 59 unique visitors](<analytics/Plausible 11.30 Update.png>).
- **Sketches:** `Loudon/images/class-sketches-page*.jpg`, `Cami/images/cami-sketches*.jpg`.

### Quotes to use

Only the first two are word for word from the notes. The rest are paraphrased, so don't put them in quotation marks.

1. *"If you're only connecting with somebody in class, it's not really gonna go anywhere."* (interview, [notes](notes/Loudon_3Interviews_Notes.md))
2. It's hard to join *"a pre established thing"* unless *"they make it clear that you're invited."* (Jonah, interview)
3. A woman tester wouldn't feel comfortable or safe being randomly grouped with all men. This led to comfort settings. ([V1 notes](notes/Loudon_V1_User_Testing_Notes.md))
4. A tester said it made meeting people into a game of sorts. ([V1 notes](notes/Loudon_V1_User_Testing_Notes.md))
5. A tester said from the start she'd never use it, because she'd rather walk up to people on her own. It's built for people who find that first step hard. ([Madi's log](Madi/logs/week-nov30.md))

## Gaps to fill in before publishing

These things aren't recorded anywhere in the repo, so a case study shouldn't guess at them:

1. **Evidence for the Dec 9 final review.** The head count is in: **16 people live at once**, our peak, now recorded in [numbers.md](numbers.md). What is still missing is proof of it — a recording, a photo of the room, or a screenshot of the server's live count — and a write-up of what happened and what people said.
2. **A screenshot of the final Plausible number.** [numbers.md](numbers.md) now says 154 people reached (26 counted by hand + 128 unique visitors on Plausible), but the last dashboard screenshot in [analytics/](analytics/) is from Nov 30 (59). Add one showing 128 as proof.
3. **Why the team picked Open Seat** over Cami's and Madi's party game concepts in Week 2.
4. **Who owned what.** The team roles in [README.md](README.md#team) still say TBD. From the history: Loudon built Open Seat V1–V3, the visual directions and analytics; Madi built Tablemates, V4/Side Quest, the mascots and the branding; Cami built the sticker board and ran testing sessions. All three tested every week.
5. **The group Figma file.** It's listed as a deliverable, but the link was never added to the README.
6. **The fix for the disappearing-group bug.** V3 testing found it, but no log says when or how it was fixed.
