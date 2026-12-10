# Changelog

Every version is published as a GitHub release when a merge changes the version in `VERSION` (`.github/workflows/auto-release.yml`). Add a `## <version>` section here in the same change.

## 1.0.0

First versioned release. The specification's own version history (`slides.md`) dates this content to 12 Sep 2026.

- `skill/SKILL.md`: a Claude Code skill that designs slides as a presentation art director would, with 6 Presentation Parameters, compositions for 9 slide types, 7 compositional principles, an anti-pattern table and a craft checklist run on every slide.
- `slides.md`: a portable design spec to drop into any project root, with YAML design tokens, layout diagrams, 3 example design systems, a 4-step generation protocol, Marp CSS, and guides for Gamma, Google Slides, PowerPoint, Figma, Reveal.js and Canva.
- Also shipped as part of Kosha (`npx kosha-skills add presentation-design`).
