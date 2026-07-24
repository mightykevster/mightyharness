# Attribution & sources

`mightyharness` is a synthesis. Its `SKILL.md` deliberately carries no citations
in the body — a skill is an instruction set, not a bibliography — so the
scholarship lives here. Every mechanism in the skill is stated as plain design
guidance; this document records where each one came from and, where the source
is licensed, the terms under which its ideas are reused.

The originating reframe — *an idea is a function, and the real engineering work
is the harness around whatever executes it* — surfaced from a review of Google's
whitepaper [**"The New SDLC With Vibe Coding"**](https://www.kaggle.com/whitepaper-the-new-SDLC-with-vibe-coding)
(Addy Osmani, Shubham Saboo, Sokratis Kartakis; Kaggle, 2026; author mirror
[here](https://addyosmani.com/blog/new-sdlc-vibe-coding/)), by way of a public
video walkthrough by Cole Medin ([YouTube](https://www.youtube.com/@ColeMedin) ·
[GitHub](https://github.com/coleam00)).

## Third-party skills (ideas reworded under their licenses)

Mechanisms below are re-expressed in `mightyharness`'s own words; no source text
is copied. Attribution is provided as required by the respective licenses.

- **[`agents-best-practices`](https://github.com/DenisSergeevitch/agents-best-practices)**
  — Denis Sergeevitch — MIT License.
  Primary structural influence: the scope framing (agents in general, not coding
  agents as a subdomain), the "default to a concrete blueprint, not advice"
  posture, the output-blueprint base for the design template, and the
  non-negotiable-principles style behind the Laws.

- **[`agentic-harness-patterns-skill`](https://github.com/keli-wen/agentic-harness-patterns-skill)**
  — keli-wen — MIT License.
  Six generalized patterns behind several template sections: memory layering
  (instruction / auto / session-extraction), lazy-loaded skills with progressive
  disclosure, tools-and-safety (fail-closed, per-call side-effect classification),
  context engineering (select / write / compress / isolate), multi-agent
  coordination, and lifecycle/extensibility.

- **[`harness-engineering-skill`](https://github.com/xixiaoshui-droid/harness-engineering-skill)**
  — xixiaoshui-droid — MIT License.
  Source of one borrowed component: **Evolution Assessment** — tagging every
  guardrail as a temporary patch for the current executor's weakness
  (`deprecatedWhen: <condition>`) or a durable pattern that survives model
  upgrades.

- **[`lopopolo/harness-engineering`](https://github.com/lopopolo/harness-engineering)**
  — Ryan Lopopolo — CC BY 4.0.
  Organizational-context playbooks; reference-level influence on the safety,
  approvals, and observability sections.

## Research

Concrete mechanisms adopted from recent research on recursive-loop optimization
and iterative self-correction.

- **SkillOpt** — [arXiv:2605.23904](https://arxiv.org/abs/2605.23904); Microsoft;
  PyPI [`skillopt`](https://pypi.org/project/skillopt/) — the bounded-edit
  self-improvement mechanism behind the `deprecatedWhen` tag: diagnose the
  failure cause in natural language, propose an edit scoped to the failing
  component, validate it against previously-passing cases to catch regressions,
  and log rejected edits so the same bad fix is not re-proposed.
- **SkillRevise** — [arXiv:2606.01139](https://arxiv.org/abs/2606.01139); HKUST;
  [code](https://github.com/HKUST-KnowComp/skillrevise) — cold-start variant of
  the same bounded-edit loop, for a first-run skill with no accumulated
  trajectory yet.
- **SkillAxe** — [arXiv:2606.10546](https://arxiv.org/abs/2606.10546); Microsoft
  — evaluation-guided skill-quality diagnosis; sharpens the "diagnose the failure
  cause" step.
- **AutoResearch** — [arXiv:2607.02520](https://arxiv.org/abs/2607.02520) —
  execution-grounded verification (claims validated by actual execution, not
  self-report) and the four-role topology (hypothesis → implementation →
  independent verification → composition) offered as an executor-topology option.
- **Karpathy's autoresearch** —
  [github.com/karpathy/autoresearch](https://github.com/karpathy/autoresearch) —
  the minimal-infra write → run → evaluate → iterate loop that anchors the
  default core loop.
- **AIDE²** —
  [Weco AI: first evidence of recursive self-improvement](https://www.weco.ai/blog/first-evidence-of-recursive-self-improvement)
  — ran that loop on itself and had to defend against reward hacking; the
  concrete failure mode behind the autoimmune-verification anti-pattern.
- **Harness-Bench** — [arXiv:2605.27922](https://arxiv.org/abs/2605.27922) —
  testing the harness with the model held as a controlled variable; behind the
  harness eval protocol.
- **MetaSkill-Evolve** — [arXiv:2607.05297](https://arxiv.org/abs/2607.05297) —
  recursive self-modification of a loop's own governance; cited as a known risk
  to discuss, held **out of scope** as a mechanism to build in.

## Cross-domain synthesis

Several safety mechanisms were confirmed by disciplines that solved
structurally analogous problems before LLMs existed. The concept is used; the
attribution is the discipline. Links are entry points for further reading.

- **Toyota andon / jidoka** — <https://en.wikipedia.org/wiki/Andon_(manufacturing)>
  — the graduated halt (soft-stop as a review request before a hard-stop) and
  the mandate that self-correction loops be externally interruptible.
- **Aviation [sterile-cockpit rule](https://en.wikipedia.org/wiki/Sterile_flight_deck_rule)**
  — the cockpit-chatter anti-pattern (no exploratory action during a critical
  task window).
- **Control-theory stability margins** —
  [gain/phase margin](https://en.wikipedia.org/wiki/Phase_margin) — bounded loops
  with an explicit oscillation/divergence detector rather than "loop until
  success."
- **Cybersecurity [blast-radius](https://www.beyondtrust.com/resources/glossary/blast-radius)
  containment** — stating the worst irreversible outcome per autonomous action
  and how it is bounded.
- **Structural-engineering
  [fracture-critical](https://en.wikipedia.org/wiki/Fracture_critical_bridge)
  redundancy** — the single-point-of-failure audit; the fix for a load-bearing
  single judgment is an alternate path, not a stronger single part.
- **Immunology, [central-tolerance](https://en.wikipedia.org/wiki/Central_tolerance)
  failure** — the autoimmune-verification anti-pattern: a verifier that shares
  the executor's blind spots is not independent. That two unrelated domains (AI
  reward hacking and immunology's central-tolerance failure) converge on the
  same failure class is the reason it is treated as a first-class check.

## Considered, not used

- **[`revfactory/harness`](https://github.com/revfactory/harness)** (Apache 2.0)
  — generates multi-agent teams rather than scaffolding a single goal; the naming
  collision with it is why this skill is `mightyharness`. It remains relevant
  reference material for the multi-agent-team executor option, not a structural
  basis.
- **[`netresearch/agent-harness-skill`](https://github.com/netresearch/agent-harness-skill)**
  — solves repo-level CI enforcement for agent-readiness, a different problem.
- **[`RUCAIBox/awesome-agent-harness`](https://github.com/RUCAIBox/awesome-agent-harness)**
  — an academic survey resource list; reference-only.
