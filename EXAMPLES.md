# Examples

One worked example per skill: what you say, and what the skill does.

The outputs are short, hand-written illustrations, not exact captures. Real runs give longer, more detailed answers.

---

## `deathby-slides`

**Try saying:** "Make slides for my talk"

**You:** *"Make slides for my 10 minute talk on why we should move to a four day week."*

**deathby-slides:** Asks who the audience is and whether you will present live. Then it outlines the talk as one message per slide, writes what you will say into the speaker notes, and builds the slides with a few words each:

```
Slide 4 (dark background, 3 objects)
  Same output  [small]
  32 hours     [very large]
  [photo of an empty office on a Friday]

Notes: "In the six month trial, the team shipped the same
amount of work in 32 hours as it had in 40..."
```

Every slide is checked against the five rules from David JP Phillips's talk "How to Avoid Death by PowerPoint": one message, no sentences, the main thing is the largest, a dark background with contrast that guides the eye, and six objects or fewer. Give it a deck you already have and it lists what it would change and why, then waits for your approval. You choose to go one slide at a time or approve the whole plan at once.

---

## `distill-video`

**Try saying:** "Distill this video"

**You:** *"Distill this video: https://www.youtube.com/watch?v=..."*

**distill-video:** Gets the transcript (through `watch-video` if it is installed, otherwise it asks you to paste one), reads all of it, and returns short notes:

```
# How to Price a Side Project
Source: Example Channel · 48 min · teaching

## The Video in 60 Seconds
...
## Key Ideas
### Charge before you build [00:04:12]
...
## Put This Into Practice
- Write one sentence that names who pays and what they pay for.
```

The notes cover the main message, key ideas, lessons, and things to try. They mark what the speaker said apart from what the skill inferred.

---

## `harden-vps`

**Try saying:** "Harden my server"

**You:** *"I just rented a new VPS. Lock it down so only I can get in."*

**harden-vps:** Starts with a read-only check and reports what it finds in plain language:

```
Admin user   gap    only root exists, and it logs in with a password
SSH          risk   password logins are on, port 22 is open to the internet
Firewall     gap    off
Updates      pass   nightly security updates are on
```

Then it works through the gaps in a safe order. It creates an admin user with your public key and stops so you can test the login from a new window. It installs Tailscale, closes every port to the public internet, and has you confirm the old address times out. Only then does it turn off root and password logins. It never reboots without you saying so.

---

## `known-methods`

**Try saying:** "What known methods apply here?"

**You:** *"I'm building a skills marketplace with star ratings, install counts, and a weekly trending list. What known methods apply?"*

**known-methods:** Breaks the product into problems in plain words, finds the field that already studied each one, checks each method against a source, and saves a ranked report:

```
## Top findings
1. Sorting by average stars puts a 5-star skill with one vote on top
   → Bayesian average or Wilson score lower bound (Verified)
2. A trending list built on raw weekly installs always favors the
   biggest skills → time-decayed ranking (Verified)

## Traps that apply
- Goodhart's law: once authors learn what puts a skill on the
  trending list, they will chase that number.
```

Ask about one problem, like "how do I tell if my AI grader agrees with people?", and it answers in chat with the method's name, the best fit for your data, when it breaks, and a source.

---

## `meeting-prep`

**Try saying:** "Prep me for my meeting with Dana"

**You:** *"Prep me for my 2pm with Dana."*

**meeting-prep:** Finds the 2pm on your calendar and sees that Dana and Sam from Acme are invited. It checks your second brain, notes it was last updated 18 days ago, and suggests updating it first. Then it reads your notes on Dana, Sam, and the Acme projects and saves a brief:

```
# Meeting prep: Acme website check-in
Tue, Nov 17 · 2:00 PM · 30 min · Dana Ruiz, Sam Lee
Notes last updated: Oct 30. Your Nov 3 call with Dana is not in your notes.

## Project status
| Project | Status | Last update | Open or blocked |
| Website redesign | Late | Oct 28 | Waiting on Acme for copy |

## Hard things to say
### The launch date is slipping
- Open with: "I need to be straight with you about the launch date."
...
## Close the meeting
- [ ] Each action item has one owner and a date
```

When the meeting ends, paste your notes and it saves them to your second brain for next time.

---

## `new-skills-repo`

**Try saying:** "Make a skills repo"

**You:** *"I want to share my skills with other people. Make me a skills repo."*

**new-skills-repo:** Asks in one round for the repo name, your GitHub username, what the skills are for, and which skills to include. It restates your answers, shows the file tree and README outline, and waits for a yes. Then it builds the repo with a README, install steps, plugin manifests, `AGENTS.md`, and a license, and checks that every link and install command is correct.

---

## `read-social`

**Try saying:** "Read this tweet"

**You:** *"Read this tweet: https://x.com/example/status/1234567890"*

**read-social:** Tries free ways to read the post first, and asks before using a paid service. It returns one line plus the same JSON shape for every site:

```
@example · x · 2026-10-03 · "The post text..."
```

```json
{
  "platform": "x",
  "author": { "handle": "@example", "name": "Example Person" },
  "posted_at": "2026-10-03T16:53:00Z",
  "text": "The post text.",
  "engagement": { "likes": 51, "reposts": 13, "replies": 9, "views": null }
}
```

If part of the data is missing, it says what is missing and what would get it.

---

## `revise-plan`

**Try saying:** "Poke holes in my plan"

**You:** *"Poke holes in my plan for moving across the country in March."* (with the plan pasted or in a file)

**revise-plan:** Saves the plan to a working file, such as `cross-country-move-plan-revisions.md`, and reviews it for gaps, order, and risks. It replies with:

- **Verdict:** Revised, Blocked, or Converged.
- **Material issues:** ranked by severity, each with the smallest fix. Example: "High: the movers are booked before the lease is signed. Sign the lease first."
- **Revised plan:** written to the working file, ready for the next run.

Run it again after you make changes. It stops changing the plan once nothing material is left to fix.

---

## `watch-video`

**Try saying:** "Watch this video"

**You:** *"Watch this Loom: https://www.loom.com/share/..."*

**watch-video:** Checks what tools your computer has, gets the transcript from the site's captions or from Whisper running on your computer, and saves it to a folder:

```
loom · Weekly Update · 12:40 · transcript · 1,842 words
videos/loom-weekly-update-2026-10-04/
```

Ask for "key moments" to add screenshots of what is on screen. Ask for "multimodal" to send the video to Google Gemini. It asks before uploading anything.
