# claude-standup-skills

Claude skills for writing in the voice of seven stand-up comedians. Each skill codifies the structural moves, rhetorical patterns, and anti-patterns extracted from close analysis of the comedian's published work.

## Why I built this

I generate [daily news briefings](https://gist.github.com/vkorost/0e8c856085a9b07b560f6dca8704d4db) with Claude. For each day of the week I wanted a different comedic voice from the comedians whose stand-up I most enjoy. This repository is the result: one skill per comedian, packaged in Anthropic's SKILL.md format, ready to be loaded into Claude.

The personal use case is rotation. The public use case is whatever a reader makes of it.

## How it works

Pre-trained models know these comedians in a general sense. Claude can produce a passable Gervais imitation cold-prompted. But that knowledge is derived from secondary sources (criticism, quoted excerpts, fan discussion) and from whatever primary material happened to land in public web crawls. It is diffuse. Cold-prompted output drifts toward a generic blend of comedic patterns shaped more by Claude's default register than by the specific comedian's voice.

These skills work differently. Each one codifies the structural moves, rhetorical patterns, linguistic fingerprints, and anti-patterns of a specific comedian's voice, distilled from close analysis of their published work. When loaded as a skill, the file provides explicit structured guidance that activates and disciplines the model's existing knowledge against a more rigorous voice specification than the model could derive on its own.

The skills are not raw material the model lacks. They are the analytical framework that turns diffuse model knowledge into disciplined output.

## Skills included

- **George Carlin** — philosophical, percussive comedy targeting institutions and euphemism through short declarative sentences and list bits.
- **Louis CK** — self-implicating, confessional, absurdist-escalation comedy with honest-terrible-person structure and conversational stumbling delivery.
- **Ricky Gervais** — aggressive-clarity comedy with reductio ad absurdum, false-premise-defended-as-fact, and scientific reasoning as the engine.
- **Bill Hicks** — prophetic, furious, sincere comedy with anti-institutional and mystical themes.
- **Bill Maher** — smug-rational topical political comedy with deadpan absurdist extension, slogan-ready punchlines, and anti-piety as the consistent target.
- **Colin Quinn** — frustrated-civic-worrier comedy using historical analogy and thesis-illustration-pile-on structure.
- **Doug Stanhope** — libertarian, no-positive-vision comedy built on personal sovereignty and confession as credential.

## Usage

1. Open Claude.ai. Go to Settings → Capabilities → Skills.
2. Click "Create new skill" or "Upload skill."
3. Provide the `SKILL.md` from the chosen comedian's folder (and any supporting files in that folder).
4. Once installed, invoke the skill by asking Claude to write something "in the voice of [comedian name]" or by referencing the skill name directly. Claude will load the skill description and follow its guidance.

The same skills work in Claude Code if you place the skill folder under your local `~/.claude/skills/` directory.

## Example output

- [AI-generated Ricky Gervais stand-up bit on the Musk vs. OpenAI trial](https://gist.github.com/vkorost/3063f9455a0ef1cf9f23214c3a0e090f) — a worked example using the Ricky Gervais skill.

## Scope and disclaimer

These skills are style pastiches built for personal creative use. They are not endorsements of any comedian's views, conduct, or politics. They do not reproduce any comedian's actual material; they describe structural patterns of voice for Claude to apply to new content.

Output generated using these skills is AI-generated pastiche. It should be clearly labeled as such and never represented as the comedian's actual work.

The structural analyses are based on publicly available stand-up performances, recordings, and transcripts.

## Built with

Claude (claude.ai). AI was used in both the analysis of source material and in the drafting of the skill files. Final selection, editing, and curation are mine.

## License

MIT. See LICENSE.
