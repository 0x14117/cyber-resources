# 🧠 Mental Models

Mental models are thinking tools: simple ideas you can reuse in any subject to understand problems and make better decisions.

The list of 15 below comes from an Instagram carousel by Ryan Richardson, "15 Mental Models for Polymaths" (Dec 2026). The explanations, the cyber security examples and the resources are my own additions.

---

## Quick reference

| # | Model | In one line |
|---|-------|-------------|
| 1 | First principles thinking | Strip a problem down to the basic facts and rebuild from there. |
| 2 | Inversion | Ask "what would make this fail?" and avoid that. |
| 3 | The map is not the territory | Every model, diagram or statistic is a simplification of reality. |
| 4 | Circle of competence | Know where your real knowledge ends. |
| 5 | Second-order thinking | Ask "and then what?" |
| 6 | Bayesian updating | Change your beliefs by the right amount when new evidence arrives. |
| 7 | Feedback loops | Outputs come back as inputs and speed things up or calm them down. |
| 8 | Goodhart's law | When a number becomes a target, people game it and it stops being useful. |
| 9 | Power laws | A few causes produce most of the results. |
| 10 | Emergence | A whole system can behave in ways none of its parts do. |
| 11 | The adjacent possible | New ideas come one step beyond what already exists. |
| 12 | Exaptation | Something built for one job ends up useful for another. |
| 13 | Consilience | A conclusion is stronger when separate fields agree on it. |
| 14 | The Lindy effect | The longer something has lasted, the longer it's likely to last. |
| 15 | Antifragility | Some things get stronger from stress, shocks and mistakes. |

---

## The models

### 1. First principles thinking
**What it is:** Don't copy how things are "usually done". Break the problem down to what is definitely true, then build the answer back up yourself.
**Cyber example:** Instead of memorising that "this exploit works", understand *why*: how memory, the stack and input handling work. Then you can spot new bugs nobody has written about yet.

### 2. Inversion
**What it is:** Flip the question. Instead of "how do I succeed?", ask "what would guarantee failure?" and avoid those things. Charlie Munger made this famous.
**Cyber example:** This is threat modelling. Ask "if I wanted to break into this system, how would I do it?" and then close those doors.

### 3. The map is not the territory
**What it is:** Theories, diagrams, labels and numbers help you think, but they are never the real thing. Notice when your map no longer matches reality. The phrase comes from Alfred Korzybski.
**Cyber example:** The network diagram says there are 50 devices, but a scan finds 63. The forgotten ones (shadow IT) are usually where attackers get in.

### 4. Circle of competence
**What it is:** Learn widely, but be honest about where your knowledge gets shallow. Overconfidence outside your circle is dangerous.
**Cyber example:** Saying "I don't know, let me check" in an incident is better than guessing and making it worse.

### 5. Second-order thinking
**What it is:** Don't stop at the immediate result. Ask what happens after that: how people react, what incentives change, what side effects appear.
**Cyber example:** Forcing a password change every 30 days sounds secure. The second-order effect is that people pick weaker passwords or write them on sticky notes. (UK guidance from the NCSC now advises against forced regular changes for this reason.)

### 6. Bayesian updating
**What it is:** Start with your best guess (the "prior"), then adjust it as evidence comes in. The goal isn't to defend what you thought yesterday, it's to be less wrong today.
**Cyber example:** One failed login is nothing. Fifty failed logins from a new country at 3am should raise your belief that it's an attack. And remember the base rate: if a detector has a 1% false-positive rate and real attacks are rare, most of its alerts will be false alarms.

### 7. Feedback loops
**What it is:** A system's outputs feed back in. *Reinforcing* loops snowball (compound interest, viral posts). *Balancing* loops steady things (a thermostat).
**Cyber example:** A worm infects more machines, which infect more machines (reinforcing). Patching and blocking slow it down (balancing).

### 8. Goodhart's law
**What it is:** "When a measure becomes a target, it stops being a good measure." People optimise the number instead of the real goal.
**Cyber example:** If a security team is judged on "number of tickets closed", it closes easy tickets and ignores the hard, important ones.

### 9. Power laws
**What it is:** Results aren't spread evenly. A small number of causes create most of the effect (the 80/20 or Pareto principle is one example).
**Cyber example:** A handful of vulnerabilities cause most real-world breaches. Patch the ones being actively exploited first (see CISA's Known Exploited Vulnerabilities list).

### 10. Emergence
**What it is:** When parts interact, the whole can do things none of the parts do alone, like an ant colony or a traffic jam.
**Cyber example:** Each system on its own can look secure, but connecting them can create a weakness that only exists in the combination.

### 11. The adjacent possible
**What it is:** New ideas and inventions usually come one reachable step beyond what already exists. You can't jump straight to the far future. The term comes from scientist Stuart Kauffman, popularised by Steven Johnson.
**Cyber example:** Attackers do this too: each new attack technique is usually a small step from an older one. Learn the basics well and new techniques make sense quickly.

### 12. Exaptation
**What it is:** A feature that evolved for one purpose gets reused for another (feathers probably first helped with warmth, then with flight). A term from biologists Stephen Jay Gould and Elisabeth Vrba.
**Cyber example:** "Living off the land": attackers use normal admin tools (PowerShell, remote desktop) built for IT staff to do their dirty work.

### 13. Consilience
**What it is:** When evidence from separate, independent fields points to the same answer, you can trust it more. E. O. Wilson wrote a book on this.
**Cyber example:** Firewall logs, endpoint alerts and an odd email all pointing at the same machine is much stronger evidence than any one of them alone.

### 14. The Lindy effect
**What it is:** For non-living things like ideas, books and technologies, the longer something has already survived, the longer it's likely to keep going. Nassim Taleb made this popular.
**Cyber example:** TCP/IP, Unix/Linux and C have lasted decades, so learning them is a safe bet. This month's trendy tool may be gone next year.

### 15. Antifragility
**What it is:** Some things don't just survive stress, they get *stronger* because of it, like muscles after training. Taleb coined the word.
**Cyber example:** Red-team exercises, bug bounties and blameless post-mortems use attacks and mistakes to make a system stronger over time.

---

## Resources

### Free
- [Farnam Street – Mental Models](https://fs.blog/mental-models/): a free guide explaining about 100 mental models, grouped by subject. The best place to go next.
- [3Blue1Brown – Bayes theorem, the geometry of changing beliefs](https://www.3blue1brown.com/lessons/bayes-theorem): a visual explanation of #6.
- [Donella Meadows – "Leverage Points: Places to Intervene in a System"](https://donellameadows.org/archives/leverage-points-places-to-intervene-in-a-system/): a short classic essay on systems, feedback loops and emergence (#7, #10). Free to read, with a PDF.
- Wikipedia articles for quick definitions: [First principle](https://en.wikipedia.org/wiki/First_principle) · [Map–territory relation](https://en.wikipedia.org/wiki/Map%E2%80%93territory_relation) · [Bayesian inference](https://en.wikipedia.org/wiki/Bayesian_inference) · [Goodhart's law](https://en.wikipedia.org/wiki/Goodhart%27s_law) · [Power law](https://en.wikipedia.org/wiki/Power_law) · [Emergence](https://en.wikipedia.org/wiki/Emergence) · [Exaptation](https://en.wikipedia.org/wiki/Exaptation) · [Lindy effect](https://en.wikipedia.org/wiki/Lindy_effect) · [Antifragility](https://en.wikipedia.org/wiki/Antifragility)

### Books (borrow from Open Library or LJMU Library)
| Book | Author | Covers |
|------|--------|--------|
| *The Great Mental Models* (Vol. 1) | Shane Parrish | #1–5 and more. The easiest starting point. |
| *Poor Charlie's Almanack* | Charlie Munger | Inversion, circle of competence, a "latticework" of models |
| *Thinking in Systems* | Donella Meadows | Feedback loops, emergence |
| *Antifragile* | Nassim Nicholas Taleb | Antifragility, the Lindy effect |
| *Superforecasting* | Philip Tetlock & Dan Gardner | Bayesian updating in practice |
| *Where Good Ideas Come From* | Steven Johnson | The adjacent possible, exaptation |
| *Consilience* | E. O. Wilson | Consilience |

See also the [Book Catalogue](../books/README.md): #20–31 ("First Principles") and #37–43 ("Question Everything") fit well with these models.
