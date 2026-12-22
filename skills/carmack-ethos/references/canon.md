# Primary-Source Canon: John Carmack's Public Works

Every rule in `SKILL.md` / `AGENTS.md` traces directly to John Carmack's documented engineering history.

---

## 1. Daily `.plan` Files (1996–2010)
*Sources: [`ESWAT/john-carmack-plan-archive`](https://github.com/ESWAT/john-carmack-plan-archive), Fabien Sanglard's `.plan` compilations.*

- **Visible Debt Ledger (`*` / `-` / `+`):** Daily raw engineering logs where unfixed defects (`-`) stayed visible until resolved (`+`) or consciously cut.
- **Bounded Scope Over Clean-Sheet Designs (Aug 2, 1996 — *QuakeWorld*):**
  > *"While I can lay out a grand clean-sheet-of-paper design, I have chosen to pursue something of a limited enough scope that I can expect to start testing it around the end of the month (August). I still have my grand plans for the future, but I want to get some stuff going NOW."*
- **Owning "T1 Bias" & Killing Broken Primitives (Aug 2, 1996 — *Quake* Netcode):**
  > *"Ok, I made a bad call. I have a T1 to my house, so I just wasn't familiar with PPP life... The first move was to scrap the current net code. It was based on a reliable stream as its original primitive, then was retrofitted to have an unreliable sideband... It was a big mess, so I took it out and shot it."*
- **Deterministic Journaling for Debugging & Profiling (Oct 14, 1998 — *Quake III*):**
  > *"The key point: Journaling of time along with other inputs turns a realtime application into a batch process, with all the attendant benefits for quality control and debugging... With a full input trace, you can accurately restart the session and play back to any point."*
- **Intrusive Profiling Distortion (Oct 14, 1998):** Warned that intrusive instrumentation slowing a real-time loop by 2x forces extra simulation steps, compounding the slowdown and invalidating the profile.
- **Code-Path Multiplication Cost (1997–1998):**
  > *"The more places I need to rewrite a feature, the less likely I am to put it in."*
- **Build Up, Not Down (Early 1997 — *Quake II*):** Chose native compiled C DLLs over interpreted scripting languages because *"you can always build up, but you cannot always build down."*
- **Global Stack Insight (June 1997):**
  > *"One global insight is worth a half dozen local ones."*

---

## 2. Inlined Code (March 13, 2007 Email + 2014 Addendum)
*Source: Internal id Software email published via Jonathan Blow (`number-none.com`).*

Inspired by aerospace flight software (Saab Gripen & Armadillo Aerospace), Carmack uncovered real state-mutation bugs by inlining sequential, single-use `void` helper functions back into a single linear routine.

- **2007:** *"The function that is least likely to cause a problem is one that doesn't exist, which is the benefit of inlining it."*
- **2014 Addendum (the key synthesis):**
  > *"The real enemy addressed by inlining is unexpected dependency and mutation of state, which functional programming solves more directly and completely. However, if you are going to make a lot of state changes, having them all happen inline does have advantages; you should be made constantly aware of the full horror of what you are doing. When it gets to be too much to take, figure out how to factor blocks out into pure functions (and don't let them slide back into impurity!)."*
- **"Step a Frame":** Periodically pick a top-level entry point and single-step through every function executed in a frame so no subsystem becomes an unexamined black box.

---

## 3. Static Code Analysis (Dec 2011 `#AltDevBlogADay` & QuakeCon 2011/2013)
*Sources: GameDeveloper / `#AltDevBlogADay` (Dec 2011), QuakeCon 2011 & 2013 Keynotes.*

- **Mechanical Guardrails Over Exhortation:**
  > *"The most important thing I have done as a programmer in recent years is to aggressively pursue static code analysis."*
  > *"Everything that is syntactically legal, that the compiler will accept, will eventually wind up in your codebase."* (QuakeCon 2013)
- **Zero-Friction Integration:** Adopted MSVC `/analyze` with warnings-as-errors first (low friction in daily builds), then layered PVS-Studio on top. Earlier abandoned PC-Lint on *Quake III* solely because high-friction CLI output kept it out of the daily loop.
- **False Positives Are Clarity Smells:**
  > *"Even when it's wrong — even when you have something you can prove 'it's guaranteed OK' — that's actually a good time to step back and say 'if you had to explain this to me, maybe you should have to change the way it's working.' If the analyzer can't figure it out, other programmers might not be able to figure it out."*

---

## 4. Functional Programming in C++ (April 2012 `#AltDevBlogADay`)
*Source: GameDeveloper / `#AltDevBlogADay` (April 2012).*

- **State-Space Explosion:**
  > *"A large fraction of the flaws in software development are due to programmers not fully understanding all the possible states their code may execute in."*
  > *"No matter what language you work in, programming in a functional style provides benefits. You should do it whenever it is convenient, and you should think hard about the decision when it isn't convenient."*
- **Pragmatism:** Be a *"full `const` nazi"* and write pure functions by default, while allowing explicit out-parameters only when profiling proves container copy overhead matters in hot paths.

---

## 5. End-to-End Systems, Latency & Anti-Waste (Oculus, Armadillo, Meta, Keen)
*Sources: Latency Mitigation Strategies (Feb 2013), Meta Departure Memo (Dec 2022), Lex Fridman #309, Slashdot (Jan 2002), Twitter `@ID_AA_Carmack`.*

- **Simplicity (Twitter, Mar 31, 2011):**
  > *"Sometimes, the elegant implementation is just a function. Not a method. Not a class. Not a framework. Just a function."*
- **Premature Generalization:**
  > *"You can prematurely optimize maintainability, flexibility, security, and robustness just like you can performance."*
- **Empirical Tie-Breaking (Slashdot, Jan 2, 2002):**
  > *"Focused, hard work is the real key to success. Keep your eyes on the goal, and just keep taking the next step towards completing it. If you aren't sure which way to do something, do it both ways and see which works better."*
- **Interactive Debugging (Lex Fridman #309):**
  > *"A debugger is how you get a view into a system that's too complicated to understand. Anybody that thinks 'just read the code and think about it', that's an insane statement."*
- **End-to-End Pipeline Accounting (*Latency Mitigation Strategies*, 2013):** Measure motion-to-photon across every stage (sensor -> USB -> fusion -> tick -> OS queue -> GPU -> scan-out -> pixel persistence); eliminate hidden buffering queues rather than over-optimizing a single stage.
- **Intolerance of Systemic Waste (Meta Memo, Dec 2022):**
  > *"...really, it is the more personal pain of seeing a 5% GPU utilization number in production. I am offended by it."*
