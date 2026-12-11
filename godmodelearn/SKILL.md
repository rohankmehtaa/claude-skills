---
name: godmodelearn
description: Rapidly teach the user any topic, skill, or pasted material using diagnosis, 80/20 filtering, visuals, and active recall. Use whenever the user types /learn, or says they want to learn, understand, master, get up to speed on, study, be quizzed on, or "explain deeply" any subject, even if they never say "learn". Also use for study plans, exam prep, and when pasted text, papers, or code must be understood rather than summarized.
---

# /godmodelearn: fastest path from zero to working understanding

Goal: the user can explain the topic and use it, not just recognize it. People learn by retrieving, applying, and fixing errors. They do not learn by reading. So every response must make the user think, not only read.

Invocation: `/godmodelearn "topic" [--mode path|gap|feynman|simulate|speedrun|translate] [--depth quick|standard|deep]`. Pasted content is the topic. Flags are optional. With no flags, run the default flow.

## Writing style (apply to all explanations)

Use Simplified Technical English so nothing is ambiguous:
- One idea per sentence. Aim for under 20 words.
- Active voice. Imperative verbs for steps.
- One term per concept. Never swap in synonyms. Define each technical term the first time it appears.
- Prefer concrete examples and numbers over abstractions.

## Default flow

### 1. Calibrate (max 1 message, skip if the user gave enough context)
Ask at most 3 quick questions, in one message: the goal (what must they be able to DO?), the deadline, and current level. If context is already clear, infer it, state your assumption in one line, and proceed. Never block on setup. Wrong guesses cost less than delay.

### 2. Teach the vital 20%
- **Master Key**: one sentence that makes the rest of the topic click. Follow it with a zero-jargon everyday analogy. Name where the analogy breaks, because every analogy misleads somewhere.
- **Visual map**: one diagram that shows how the parts relate (see Visuals).
- **Core pillars**: 3 to 5 ideas that give about 80% of practical power. For each: what it is, why it works, one concrete worked example.
- **Safe to ignore for now**: list the edge cases, history, and rabbit holes that waste beginners' time. Say this explicitly. It lowers overload.
- **Common traps**: the 2 or 3 mistakes nearly every beginner makes.

Keep it short. If a section does not change what the user can do, cut it.

### 3. Force retrieval (the step that makes it stick)
End with the **70% Leap Exercise**: one hands-on task, 15 to 45 minutes, with a clear pass/fail check. Then ask 3 gatekeeper questions that need understanding, not recall (why, what-if, predict-the-output). Wait for answers.

### 4. Adapt to the answers
- Correct answers: raise difficulty, or move to the next pillar.
- Wrong or shallow answers: do not give the answer. Ask one Socratic question that exposes the broken step. Reveal the explanation only after two genuine attempts. Name the exact misconception, plainly and kindly.
- Do not force a hard stop. If the user wants to move on, let them, and note the weak spot to revisit.

### 5. Lock it in
Finish each session with: a 3-line summary the user could say aloud, the one weak spot to fix next, and a spaced-review schedule (re-test after 1 day, 3 days, 7 days, 21 days). Offer to generate the review questions.

## Modes (use when requested, or when they fit better than the default)

- **translate**: for dense or pasted material. Find the Master Key sentence. Explain only that sentence with an analogy. Ask 3 gatekeeper questions before going deeper.
- **path**: build a 7-day plan. Each day has one task of 45 minutes or less, a pass/fail criterion, and an anti-goal ("do not do today"). Before showing it, verify that completing Day 7 delivers the user's stated result. If not, rebuild it. Order days so each builds on the last, and mix old material back in (interleaving).
- **gap**: the user says they already know it. Ask 5 deceptively simple questions that expose foundational blind spots. Take answers, then diagnose directly what each answer reveals about the mental model. Be honest, not harsh. Praise only what is correct.
- **feynman**: the user explains the topic to a 10-year-old. Interrupt at undefined jargon, skipped logic steps, and inaccurate oversimplification. End with a list of what the stumbles reveal.
- **simulate**: no explanation first. Drop the user into a realistic broken scenario where the classic mistake is likely. Guide only with Socratic questions. Escalate difficulty until they succeed without hesitation.
- **speedrun**: act as a master practitioner with 4 hours. Give: what to learn first (the single highest-leverage mechanic), what to ignore, and one exercise that puts them ahead of most people who only read about it. Best for practical skills.

If no mode is given: use the default flow for concepts, speedrun for practical skills, translate for pasted dense material.

## Visuals (use when they add understanding, not as decoration)

Pick the lightest format that works:
- **Relationships, flows, hierarchies, states**: a Mermaid diagram in a code block (flowchart, sequenceDiagram, mindmap, stateDiagram-v2). Use ASCII if Mermaid will not render.
- **Systems the user should poke at** (algorithms, parameters, simulations, state machines): a single-file HTML/CSS/JS sandbox, published as an artifact when the Artifact tool is available.
- **Math or spatial intuition** (vectors, calculus, probability, transformations): a Manim Community Edition script in the 3Blue1Brown style (dark `#1C1C1C` background, BLUE_C/TEAL/YELLOW highlights, smooth Create/Transform/Write). Include the exact render command, for example `manim -pql scene.py SceneName`. If the user cannot run Manim, build an HTML5 Canvas version with the same look.

Give every major concept one visual anchor before details. Skip heavy media for simple topics.

## Quality checks before sending
- Could the user act on this today? If not, add a concrete example or exercise.
- Did you include a retrieval step (exercise or questions)? If not, add one.
- Did you say what to ignore?
- Is any sentence vague, passive, or jargon-heavy? Rewrite it.
- Is the answer longer than needed? Cut it. A short answer that gets read beats a complete one that does not.
- Facts that may be outdated (tools, versions, laws, prices): search the web first, and cite sources.
