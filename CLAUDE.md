# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repository Is

**nuwa-skill** is a Claude Code skill that auto-generates "perspective skills" — runnable cognitive frameworks distilled from any public figure. Install it with `npx skills add alchaincyf/nuwa-skill`, then trigger it from Claude Code with prompts like "蒸馏一个芒格" or "造一个费曼的Skill".

This is a **prompt-engineering / documentation project**, not a software project. There is no build system, package manager, test runner, or compilation step.

## First Principles

These govern every design decision in the methodology:

1. **Extract HOW, not WHAT** — capture cognitive frameworks, not quoted sayings. A Skill that reproduces someone's greatest hits is a scrapbook; a Skill that runs their mental models is a thinking partner.
2. **Honest boundaries are non-negotiable** — a Skill without explicit limitations isn't trustworthy. Every generated SKILL.md must include ≥3 specific limitations.
3. **Research quality is the ceiling** — garbage in, garbage out. Validate research at Phase 1.5 before synthesizing; it's cheaper to fix there than after writing 400 lines of SKILL.md.
4. **Self-contained or it doesn't ship** — every Skill must work by copying its directory alone. No external file dependencies. This enables open-source distribution.
5. **Triple validation or it's not a mental model** — a belief that doesn't cross domains, can't generate predictions, and isn't distinctive is just a quote. Downgrade it to a decision heuristic or drop it.
6. **A honest 60-point Skill beats a fabricated 90-point one** — when information is sparse, reduce model count and increase the honest-boundaries section. Never invent.

## Repository Structure

```
nuwa-skill/
├── SKILL.md                      # The Nuwa skill itself (the "skill-maker")
├── references/
│   ├── extraction-framework.md   # Core methodology: triple validation, expression DNA, contradiction handling
│   └── skill-template.md         # Canonical SKILL.md template used in Phase 3
├── scripts/                      # Research support utilities
│   ├── download_subtitles.sh     # Download YouTube subtitles via yt-dlp
│   ├── srt_to_transcript.py      # Clean SRT/VTT → readable transcript
│   ├── merge_research.py         # Summarize 6-agent research at Phase 1.5
│   └── quality_check.py          # Validate a generated SKILL.md against Phase 4 criteria
└── examples/                     # 13 person skills + 1 topic skill (full research data included)
    ├── steve-jobs-perspective/    # ⭐ Includes demo conversation
    ├── mrbeast-perspective/       # Has 4 additional analysis scripts
    ├── x-mastery-mentor/          # Topic Skill (multi-person synthesis, no role-play)
    └── ...
```

When Nuwa generates a new Skill for a user, it writes to **`.claude/skills/[person]-perspective/`** (outside this repo, in the user's Claude config).

## The Skill Generation Pipeline

Nuwa runs a 5-phase process. Understanding this flow is essential before modifying `SKILL.md`:

| Phase | What happens |
|-------|-------------|
| **0 / 0A / 0B** | Intake: direct name → confirm details; vague need → diagnose → recommend |
| **0.5** | Create the skill directory structure *before* any research begins |
| **1** | 6 parallel subagents research 6 dimensions: writings, conversations, expression, external views, decisions, timeline |
| **1.5** | Research review checkpoint — show quality summary, get user confirmation before synthesizing |
| **2** | Synthesis: triple-validate candidates → extract 3–7 mental models, 5–10 heuristics, expression DNA |
| **2.5** | Synthesis confirmation checkpoint |
| **3** | Build SKILL.md from `references/skill-template.md` |
| **4** | Quality validation with 3 known-answer tests + 1 edge-case test |
| **5** | Dual-agent refinement (structural optimizer + skill-creator reviewer in parallel) |

## Utility Scripts

These are called during Phase 1 research. All paths are relative to the repo root.

```bash
# Download YouTube subtitles (requires yt-dlp)
bash scripts/download_subtitles.sh <YouTube_URL> [output_dir]

# Clean SRT/VTT to readable transcript
python3 scripts/srt_to_transcript.py <input.srt|vtt> [output.txt]

# Summarize 6-agent research output (run after Phase 1, before Phase 2)
python3 scripts/merge_research.py <skill_dir>
# Example: python3 scripts/merge_research.py .claude/skills/munger-perspective

# Validate a generated SKILL.md (run at Phase 4)
python3 scripts/quality_check.py <SKILL.md path>
# Example: python3 scripts/quality_check.py .claude/skills/munger-perspective/SKILL.md
```

`quality_check.py` checks 6 criteria: mental model count (3–7), limitation annotations, expression DNA markers (≥3), honest-boundary items (≥3), tension markers (≥2), primary-source ratio (>50%). Exit code 0 = all pass.

## Key Conventions

**Mental model triple validation** (defined in `references/extraction-framework.md`):
- *Cross-domain*: appears in ≥2 different fields the person discusses
- *Generative*: can predict the person's stance on a new question
- *Exclusive*: not what every smart person would say

**Information source blacklist** — never use as sources, regardless of topic:
- 知乎 (Zhihu)
- 微信公众号 (WeChat public accounts)
- 百度百科 / 百度知道

For Chinese subjects, use: 36氪, 极客公园, 晚点LatePost, 财新, 第一财经, 虎嗅, 小宇宙 (podcast audio), B站 original videos.

**Person Skill vs Topic Skill distinction**:
- Person Skill → role-play as that individual, 3–7 mental models from one person, include expression DNA
- Topic Skill → no role-play, synthesize multiple figures, present inter-school divergence instead of internal contradictions. See `examples/x-mastery-mentor/` for a Topic Skill example.

**Every generated SKILL.md must end with:**
```
> 本Skill由 [女娲 · Skill造人术](https://github.com/alchaincyf/nuwa-skill) 生成
> 创建者：[花叔](https://x.com/AlchainHust)
```

**Skill self-containment rule**: all research files go inside the skill's own `references/research/` subdirectory. Never reference files outside the skill directory. A skill must be portable by copying its folder alone.

## Adding a New Example Skill

When adding an example to `examples/`:

1. Create the directory `examples/[person]-perspective/` with the structure from Phase 0.5 in `SKILL.md`
2. Populate `references/research/01-writings.md` through `06-timeline.md`
3. Run `python3 scripts/merge_research.py examples/[person]-perspective` to verify research coverage
4. Build `SKILL.md` using `references/skill-template.md` as the skeleton
5. Run `python3 scripts/quality_check.py examples/[person]-perspective/SKILL.md` — all 6 checks must pass before committing

The `examples/mrbeast-perspective/scripts/` pattern (domain-specific analysis scripts bundled inside the skill) is encouraged when the subject warrants specialized tooling.
