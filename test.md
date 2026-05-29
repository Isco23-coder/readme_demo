# Senior Software Engineer — Technical Interview Guide
**Duration:** 45–60 minutes | **Focus:** Real project involvement, not language/algorithm knowledge

---

## Interview Structure

| Phase | Time | Focus |
|---|---|---|
| Opening | 5 min | Rapport, pick a project together |
| Project deep-dives | 25–30 min | Core — verify real involvement |
| System & decisions | 10 min | Design choices they owned |
| Wrap-up | 5 min | Their questions |

---

## Key Principle

> Ask for specifics that only someone who was truly there would know — names, dates, bugs, failures, disagreements. People who merely observed give smooth, high-level answers. People who built it stumble occasionally, remember weird edge cases, and can tell you exactly why a decision was made.

**Pay less attention to what they say. Watch what happens when you push.** Real contributors get more specific under pressure. People who weren't involved get vaguer or quietly shift the story.

---

## Red Flags — Signs They Weren't Really In the Work

- Answers only in "we" — never says "I specifically did..."
- Can't name teammates, their roles, or who owned what
- No memory of bugs, failures, or things that went wrong
- Vague on timelines — "it took a few months" for everything
- Can't explain why a decision was made, only what was decided
- Resumes ownership when pushed, but details don't add up

---

## Q1 — Which project are you most proud of and why?

**Purpose:** Opening question. Sets the tone. You want them to land on one specific project with genuine emotion — not a rehearsed elevator pitch.

### Strong answer signals ✓
- Names a specific project with a concrete outcome (e.g. "reduced checkout latency by 40%")
- Explains their personal role, not just the team's achievement
- Shows pride in solving a hard problem, not just "it went to production"
- Mentions specific teammates by name or role
- Can say what the project taught them

### Weak answer signals ✗
- Describes every project equally — no clear favourite
- Pride is about scale ("it had 10M users") not craft or problem-solving
- Says "we built a platform" — no specifics about what they personally did
- Can't explain what made it technically interesting
- Switches projects mid-answer when probed

### Follow-up probes
1. **"Why that one over the others?"**
   - Good: gives a personal reason
   - Weak: "it was the biggest one"

2. **"What was your title and who did you report to?"**
   - Good: specific name + role
   - Weak: vague org structure

3. **"How big was the team — who else was working on it?"**
   - Good: names roles/people
   - Weak: "maybe 10–15 people, I'm not sure"

### Verdict guide
| Signal | What it looks like |
|---|---|
| Hire | Specific, personal, enthusiastic. Unprompted detail. Remembers real people. |
| Maybe | Good high-level story but gets vague when pressed on their personal contribution. |
| Pass | Everything is "we". Can't say what they specifically built. Changes story under probing. |

---

## Q2 — What was your specific role — what were you personally responsible for?

**Purpose:** Core ownership check. This separates people who built things from people who attended standups.

### Strong answer signals ✓
- States a clear ownership boundary: "I owned the payment service end-to-end"
- Names specific components, modules, or services they wrote
- Can describe exactly what broke when they were on leave
- Mentions code review responsibilities — who they reviewed and who reviewed them
- Articulates what they would NOT touch — shows they understand their boundary

### Weak answer signals ✗
- Role description matches the team's description, not an individual's
- "I was involved in most parts" — no clear ownership
- Can't say what they specifically wrote vs. what a colleague wrote
- Reviewer was always a "senior" — but they can't name them
- Ownership grew mysteriously as they talk — started as contributor, ends as "lead"

### Follow-up probes
1. **"Were you the sole owner of any component or module?"**
   - Good: yes, names it clearly
   - Weak: "sort of, we shared it"

2. **"Who reviewed your code? Who did you review?"**
   - Good: names people
   - Weak: "we had a review process" with no specifics

3. **"What would have broken or been delayed if you weren't on this project?"**
   - Good: specific module/feature
   - Weak: "the team would have managed"

### Verdict guide
| Signal | What it looks like |
|---|---|
| Hire | Clear ownership of a named component. Can describe the boundaries precisely. Knows exactly who depended on their work. |
| Maybe | Had ownership but shared it. Contribution is real but hard to isolate. |
| Pass | Everything was shared. No module they can claim. Review process was vague. Story shifts under pressure. |

---

## Q3 — Tell me a specific technical decision you made personally.

**Purpose:** Tests whether they actually drove decisions or just implemented what was handed to them. Real contributors have opinions and can defend them.

### Strong answer signals ✓
- Names the decision immediately — e.g. "switched from REST to gRPC for internal services"
- Explains the alternatives they genuinely considered and why they were rejected
- Mentions who disagreed with them and how it was resolved
- Owns the outcome — including if it was the wrong call
- Would make a different call today and can say why

### Weak answer signals ✗
- Decision was actually the team's or the architect's — they just implemented it
- No alternatives considered — "we just used Kafka because that's what we used"
- No one disagreed — everything was smooth consensus
- Can't articulate the trade-off, only the outcome
- Decision was about process (stand-ups, sprint length), not technology

### Follow-up probes
1. **"What options did you consider and rule out?"**
   - Good: names 2–3 options with real reasons
   - Weak: "we evaluated a few things"

2. **"Who did you disagree with, and what happened?"**
   - Good: remembers a specific debate
   - Weak: "everyone was aligned from the start"

3. **"Would you make the same call today?"**
   - Good: reflects genuinely, may say no
   - Weak: "yes, it worked out fine"

### Verdict guide
| Signal | What it looks like |
|---|---|
| Hire | Owns a real decision with a clear rationale. Remembers who pushed back. Can revisit it critically. |
| Maybe | Was part of a decision but not the driver. Can explain the trade-off but didn't make the final call. |
| Pass | All decisions were top-down. They implemented, never decided. Or: every decision was "obvious" with no alternatives. |

---

## Q4 — Tell me about the hardest bug you personally debugged.

**Purpose:** Nothing reveals real hands-on experience like a debugging story. Observers can't fake the texture of a real debugging session.

### Strong answer signals ✓
- Describes a specific, non-obvious bug — race condition, memory leak, off-by-one in distributed system
- Explains the debugging process step by step — logs, profiler, bisect, hypothesis testing
- Names the actual tools used: "I used pprof", "I added Datadog traces", "I bisected the git history"
- Remembers how long it took — even if embarrassingly long
- Explains the root cause clearly and the fix specifically

### Weak answer signals ✗
- Bug is generic — "we had a performance issue and optimised some queries"
- Debugging process is hand-wavy — "we investigated and found the issue"
- Tools mentioned are whatever tools the company is known for using
- Resolution was a team effort with no clear personal contribution to finding it
- Can't explain the root cause technically — only the symptom and the fix

### Follow-up probes
1. **"How long did it take to find the root cause?"**
   - Good: gives actual time, possibly admits it was embarrassingly long
   - Weak: "a couple of days" for everything

2. **"What tools did you use — logs, profiler, debugger?"**
   - Good: specific tools + how they used them
   - Weak: "standard debugging tools"

3. **"What was the exact fix?"**
   - Good: one or two lines of what changed
   - Weak: "we updated the logic and it worked"

### Verdict guide
| Signal | What it looks like |
|---|---|
| Hire | Vivid, specific, step-by-step. Remembers the frustration. Can explain the root cause technically. Names tools. |
| Maybe | Real bug, but their role in finding it is unclear. May have found it with heavy help from a colleague. |
| Pass | Bug story is generic. No debugging process described. Fix is vague. Likely didn't debug it themselves. |

---

## Q5 — What broke, failed, or went badly — and what was your role in it?

**Purpose:** How people talk about failure reveals whether they were truly there. Observers romanticise failures. People who lived them are specific and slightly uncomfortable.

### Strong answer signals ✓
- Shares a real failure without being prompted to minimise it
- Owns their part — even if the failure was partly systemic
- Describes what went wrong technically, not just organisationally
- Remembers the post-mortem discussion and what was decided
- Explains what they changed in their own practice as a result

### Weak answer signals ✗
- Failure is always the team's or the process's — not theirs
- Story is too clean — failure led to learning and everyone grew, no actual pain
- Can't describe the technical nature of what broke
- Post-mortem was "we discussed it as a team" — no specifics
- Switches the subject: "there were issues but we overcame them"

### Follow-up probes
1. **"Did you see it coming or were you surprised?"**
   - Good: honest answer either way, with reason
   - Weak: "we all knew there were risks"

2. **"What was the outcome for the team or project?"**
   - Good: real consequence — delay, rollback, on-call pages
   - Weak: "it was a good learning experience"

3. **"What would you do differently?"**
   - Good: specific engineering or process change
   - Weak: "communicate better and test more"

### Verdict guide
| Signal | What it looks like |
|---|---|
| Hire | Owns a real failure. Specific about what went wrong technically. Shows discomfort — that's authenticity. Changed something concrete as a result. |
| Maybe | Acknowledges failure happened but positions themselves on the periphery. Still shows some self-awareness. |
| Pass | No failures or only team failures. Everything is a "learning opportunity". Story is too polished. Never their fault. |

---

## Q6 — Walk me through a typical week mid-project.

**Purpose:** If they were really in the work, they can describe a week in texture — meetings, blockers, code, conversations. Peripheral people describe the process, not the reality.

### Strong answer signals ✓
- Describes the actual rhythm: standups, focused coding blocks, code reviews, specific meetings
- Mentions blockers they personally dealt with and how they unblocked
- Can say roughly what percentage of time was coding vs meetings
- Names specific people they talked to daily and why
- Mentions something unexpected that disrupted the typical week

### Weak answer signals ✗
- Week sounds like a textbook Agile sprint — no texture, no reality
- "We had standups, sprint planning, retrospectives" — process, not experience
- Can't say what they were blocked on or how they handled it
- Their week sounds identical to a project manager's, not an engineer's
- Everything was smooth and predictable — no surprises ever

### Follow-up probes
1. **"How much time were you in code vs in meetings?"**
   - Good: rough percentage with honest frustration or appreciation
   - Weak: "mostly coding" with no detail

2. **"What were you blocked on and how did you unblock yourself?"**
   - Good: specific blocker + resolution
   - Weak: "there were sometimes blockers but we resolved them"

3. **"Who did you talk to daily — and what about?"**
   - Good: names a person and a specific recurring topic
   - Weak: "the team, about the project"

### Verdict guide
| Signal | What it looks like |
|---|---|
| Hire | Rich texture. Specific people, specific blockers, specific rhythms. Can describe a messy week honestly. |
| Maybe | Has the shape of a real week but lacks specifics. Likely was there but in a more passive role. |
| Pass | Describes an ideal sprint, not a real week. No blockers. No friction. No names. Sounds like documentation, not memory. |

---

## Q7 — How did your part connect to the rest of the system?

**Purpose:** Real contributors understand the dependencies and blast radius of their work. Peripheral contributors know their own module but not what surrounds it.

### Strong answer signals ✓
- Can sketch the architecture without prompting — even verbally
- Knows what consumed their output and what they depended on upstream
- Can explain what happened system-wide if their service was slow or down
- Mentions specific failure modes or cascading issues they had to handle
- Honest about parts of the system they didn't fully understand

### Weak answer signals ✗
- Knows their own module but can't explain how it connects to anything else
- Dependencies described at a very high level — "it called the backend"
- Can't explain the failure mode if their service went down
- Architecture description matches the company's public blog post, not lived experience
- Surprises are absent — a real system always has something unexpected

### Follow-up probes
1. **"What consumed your output or called your service?"**
   - Good: names the caller and the contract
   - Weak: "the frontend, I think"

2. **"What happened upstream if your piece was slow or down?"**
   - Good: describes actual cascading failure
   - Weak: "other services would be affected"

3. **"Was there anything you didn't understand about the broader system?"**
   - Good: admits a gap honestly
   - Weak: "no, we had good documentation"

### Verdict guide
| Signal | What it looks like |
|---|---|
| Hire | Understands the full dependency graph. Can describe failure propagation. Honest about gaps. |
| Maybe | Good knowledge of their own slice. Shaky on the broader picture. Likely a real contributor but siloed. |
| Pass | Knows only their immediate code. Can't describe dependencies or blast radius. Likely only worked on an isolated feature. |

---

## Q8 — If you had to scale this system 10x, what would break first?

**Purpose:** Tests whether they understood the system's weaknesses, not just its strengths. Real engineers know where the skeletons are.

### Strong answer signals ✓
- Identifies a specific component — e.g. "the database write path, specifically the upsert on user_sessions"
- Explains why that component would fail under load
- Mentions trade-offs that were knowingly made to ship on time
- References real load testing or profiling they actually did
- Knows what monitoring/alerting existed and what it didn't cover

### Weak answer signals ✗
- Answer is generic: "the database" or "the API layer" with no specifics
- No awareness of trade-offs — "we built it to scale from the start"
- Can't name any load testing or performance work they did
- Bottleneck identified is obviously the typical textbook answer for that stack
- Pivots to what they would build differently, not what would actually break

### Follow-up probes
1. **"Did you ever do load testing or profiling on this system?"**
   - Good: yes, names tool and what they found
   - Weak: "the team did some testing"

2. **"Were there bottlenecks you knew about but didn't fix?"**
   - Good: names one honestly
   - Weak: "we addressed everything before launch"

3. **"What trade-offs were made to ship on time?"**
   - Good: specific shortcuts with awareness
   - Weak: "we tried not to cut corners"

### Verdict guide
| Signal | What it looks like |
|---|---|
| Hire | Names a specific bottleneck with a technical reason. Aware of known shortcuts. Has done real profiling. |
| Maybe | Identifies a plausible bottleneck but can't go deep. Aware of trade-offs but vaguely. |
| Pass | Generic answer. No profiling experience. Claims no trade-offs were made. Clearly hasn't operated this system under load. |

---

## Topic A — Application depth

**Question:** Tell me about one of your applications in depth — how it works, what it does, and what makes it complex.

**Purpose:** Tests whether they truly understand the application or just worked on a corner of it. Senior engineers should be able to walk you through an entire system — not just their slice.

### Strong answer signals ✓
- Can describe the full application lifecycle — from request to response, or data ingress to output
- Explains what makes it non-trivial: concurrency, state management, latency, data volume
- Knows the user-facing behaviour AND the internals — can switch between both perspectives
- Mentions specific edge cases the app had to handle
- Can describe what happens under failure — retries, fallbacks, degraded modes
- Knows the pain points — places that were always fragile or poorly understood

### Weak answer signals ✗
- Describes features, not architecture — sounds like a product demo, not an engineer
- Explains only their module — can't describe the rest of the system
- Complexity described is artificial: "it handled a lot of data" with no specifics
- No mention of edge cases, failure handling, or known weak points
- Language is always past tense and passive — "the app was designed to..." not "I built it to..."
- Can't answer what happens when something goes wrong

### Follow-up probes
1. **"Walk me through what happens from the moment a user does X to when they see the result."**
   - Good: step-by-step technical trace
   - Weak: "the system processes it and returns a response"

2. **"What was the most fragile or least understood part of the app?"**
   - Good: names something specific with candour
   - Weak: "it was pretty solid, we had good tests"

3. **"If I were a new engineer joining, what would take the longest to understand and why?"**
   - Good: identifies real complexity — business logic, data model, async behaviour
   - Weak: "the codebase is quite large"

### Verdict guide
| Signal | What it looks like |
|---|---|
| Hire | Can narrate the full system. Switches naturally between user behaviour and internals. Knows the fragile parts. |
| Maybe | Deep in their own area, thinner elsewhere. Real knowledge but not full-system perspective. |
| Pass | Describes the app like a product manager. No internals. No failure handling. No sense of ownership. |

---

## Topic B — Alternative tech choices considered

**Question:** On one of your projects, what technology choices were considered and why did you go with what you did?

**Purpose:** Reveals whether they drove or influenced real decisions. Engineers who were truly involved know what was on the table and why things were rejected — not just what was chosen.

### Strong answer signals ✓
- Names at least 2 concrete alternatives that were seriously evaluated
- Explains the rejection reasons in technical terms, not just "X was better"
- Aware of the trade-offs of the chosen solution — including what was given up
- The decision was influenced or made by them, not handed down
- Outcome was validated — they can say whether the choice held up over time
- Remembers who had different opinions and how the debate was resolved

### Weak answer signals ✗
- Only one option was ever considered — "we always used X here"
- Alternatives mentioned are obviously not comparable — a strawman rejection
- Can explain what was chosen but not why alternatives were ruled out
- Decision was clearly made by a tech lead or architect — they just implemented it
- Trade-offs of the chosen solution are unknown: "it just worked well for us"
- Reasoning is entirely non-technical: "it was popular", "everyone knew it"

### Follow-up probes
1. **"What did you personally advocate for — and did you get it?"**
   - Good: takes a position, remembers the outcome
   - Weak: "I was happy with whatever the team decided"

2. **"Looking back, was it the right call? What would you change?"**
   - Good: honest reflection, may say it was wrong
   - Weak: "yes, it worked out great"

3. **"What did the chosen technology cost you — what did you give up?"**
   - Good: names a real trade-off they lived with
   - Weak: "it was pretty much the best option all round"

### Verdict guide
| Signal | What it looks like |
|---|---|
| Hire | Names real alternatives with real rejection reasons. Has an opinion. Knows the trade-offs they accepted. |
| Maybe | Aware of the decision but wasn't driving it. Can explain the outcome but not the full debate. |
| Pass | Only one option considered. No trade-offs known. Decision was clearly made above them. |

---

## Topic C — Openness to AI

**Question:** How are you currently using AI in your work, and what's your honest take on it?

**Purpose:** Not looking for AI evangelism — looking for genuine, thoughtful engagement. Senior engineers who are paying attention have formed real views, tried real tools, and can reflect critically.

### Strong answer signals ✓
- Uses AI tools actively — can name specific ones and what they use them for (Copilot, Cursor, ChatGPT, Claude, etc.)
- Has concrete examples: "it helped me generate boilerplate", "I used it to explore unfamiliar APIs faster"
- Honest about limitations — knows where it helps and where it produces wrong or unreliable output
- Has adapted their workflow — not just dabbling, but genuinely integrated
- Can discuss trade-offs: speed vs accuracy, convenience vs code quality
- Curious and reflective — even if sceptical, the scepticism is grounded in experience

### Weak answer signals ✗
- Has not used any AI tools — or uses them so rarely they have no real view
- Enthusiasm is superficial: "AI is going to change everything" with no personal examples
- Dismisses AI entirely without a technical reason — just resistance
- Uses it only for non-engineering tasks: "I use ChatGPT to write emails"
- Can't reflect on quality of AI output — no awareness of when it goes wrong
- View is entirely shaped by news/hype, not hands-on experience

### Follow-up probes
1. **"Give me a specific example where AI saved you real time on a technical task."**
   - Good: concrete task, specific tool, measurable difference
   - Weak: "it's generally quite helpful"

2. **"Where has AI let you down or produced something wrong — how did you catch it?"**
   - Good: specific failure + how they verified
   - Weak: "I always double-check everything" with no example

3. **"How do you think AI will change the role of a senior engineer in the next 2–3 years?"**
   - Good: thoughtful, nuanced, grounded
   - Weak: "it will replace most developers" or "it's just a tool, nothing will change"

### Verdict guide
| Signal | What it looks like |
|---|---|
| Hire | Active user with real examples. Honest about limits. Has adapted their workflow. Reflective about the future. |
| Maybe | Aware of AI tools but not deeply integrated. Has a view but based on limited experience. |
| Pass | Not using AI at all, or only superficially. No real opinion. Either blindly hyped or dismissive without reason. |

---

## Overall Scoring Notes

- **3+ Hire signals** → Strong candidate, likely deeply involved in their projects
- **Mix of Hire + Maybe** → Real experience but may have been a junior contributor or siloed
- **2+ Pass signals** → Significant concern about whether they actually did the work they claim
- **Any story that changes when probed** → Major red flag regardless of other signals

---

*Interview guide prepared for a 45–60 min senior software engineer technical interview.*
*Focus: depth of real project involvement, not programming language or algorithm knowledge.*