# Animation Prompt Refiner Skill

A Codex skill that rewrites rough animation and motion-design requests into clear, production-ready prompts.

It is built for:

- landing-page animation briefs
- scroll-driven animation storyboards
- Figma, Rive, Lottie, SVG/CSS, and canvas motion planning
- product-metaphor animation prompts
- turning vague direction into timeline-based execution notes

The skill uses vocabulary from [animations.dev/vocabulary](https://animations.dev/vocabulary), including entrances and exits, sequencing and timing, movement and transforms, state transitions, scroll, and interaction feedback.

## Install

Clone this repo into your Codex skills folder:

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/greenpeez/prompt-animations-skill.git ~/.codex/skills/animation-prompt-refiner
```

Restart Codex so the skill metadata is loaded.

## Use

Ask Codex to refine an animation prompt, storyboard motion, or turn rough visual direction into a structured brief.

Example:

```text
Use the animation prompt refiner skill. Turn this into a stronger prompt:
I want the coins to move in and then show yield coming out, but make it premium and scroll-based.
```

The skill will produce:

- intent
- objects
- scene states
- motion vocabulary
- trigger model
- timeline
- constraints
- acceptance checks

## Files

- `SKILL.md`: skill instructions
- `references/motion-vocabulary.md`: vocabulary reference used by the skill
