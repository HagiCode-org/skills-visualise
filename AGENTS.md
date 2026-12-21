# skills-visualise agent notes

## Root Configuration

Inherits all behavior from `/AGENTS.md` at the monorepo root. Local rules extend or override the root file for this repository.

## Project Context

This repository is one Agent Skill, `visualise`. It teaches a coding agent to produce inline SVG diagrams, HTML widgets, charts and explainers for a sandboxed renderer. The repository ships no renderer, no build step and no dependencies. The README links an upstream repository; this checkout is the HagiCode-org copy.

## Layout

- `SKILL.md`: the entry point. Its frontmatter (`name`, `description`) controls when the skill triggers. The body holds the rules that apply to every visual: output wrapper, iframe sandbox, sendPrompt bridge and visual-type routing.
- `references/design-system.md`: read before the first visual in a conversation (CSS variables, tones, typography).
- `references/diagrams.md`: structural, illustrative and Mermaid routing.
- `references/components.md`: interactive explainers, comparisons, cards and steppers.
- `references/charts.md`: Chart.js and data visualisation patterns.
- `references/client-implementation.md`: how a client renders the `visualizer` fence; the README points to it.
- `.gitea/workflows/sync-main.yml`: NAS job that keeps GitHub's `main` following the NAS `main` (fast-forward only).
- `README.md`: install and usage for people.

## Editing Rules

- Keep `SKILL.md` lean and move detail into `references/`, then link it from `SKILL.md`. The README describes this progressive disclosure, and the skill loads only the module it needs.
- Keep the frontmatter valid YAML: `name: visualise` and a quoted `description`. The description is the trigger text, so change it deliberately.
- The sandbox rules in `SKILL.md` are hard constraints: flat fills only, no `localStorage` or `sessionStorage`, no `position: fixed`, no external fetches, the CDN allowlist (`cdnjs.cloudflare.com`, `esm.sh`, `cdn.jsdelivr.net`, `unpkg.com`), and no `<html>`, `<head>` or `<body>`. A change to one of them must also be checked against the matching reference file.
- Colour comes only from the injected CSS variables and tones, so the markup stays the same in light and dark themes. Do not hard-code colours in examples.
- Mermaid diagram types use a `mermaid` fence, never a `visualizer` fence. This routing is in `SKILL.md`; keep the reference files consistent with it.
- Commit subjects in the recent history use the `docs:` and `visualise:` prefixes.
- Workflow form `local-hub-source`: commit on `main` and `git push origin main` to the NAS, which relays to GitHub. Never push to the GitHub remote directly, and never force-push.

## Verification

No build or test configuration is tracked, and no CI check runs; the only workflow, `.gitea/workflows/sync-main.yml`, relays `main` to GitHub. Check changes by reading:

- the frontmatter parses, and the `description` still names the trigger phrases;
- every `references/*.md` file that `SKILL.md` links to exists;
- examples follow the rules in `SKILL.md` (viewBox width 680px, font sizes, stroke width, corner radius).

Rendering a visual needs an agent client that implements the `visualizer` fence. This repository does not include one.

## References

- `README.md`: install paths and usage.
- `SKILL.md`: the rules every visual follows.
- `references/client-implementation.md`: client-side renderer guide.
