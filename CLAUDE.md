# CLAUDE.md

Instructions for AI assistants working with this repository.

---

## What this repository is

This repository contains two assistive AI prompt agents — Sullivan and Keller — designed for blind and low-vision users. They are custom instruction prompts for ChatGPT that turn the app's live video feature into an interpretive narration tool.

- **Sullivan** narrates visual environments: atmosphere, composition, mood, light, texture, and presence.
- **Keller** interprets clothing and outfits: silhouette, fit, proportion, color harmony, and style cohesion.

Both agents are plain text prompts, not code. There is no application to build or deploy. The primary artifacts are the `.md` files containing the prompts themselves.

---

## Repository structure

```
README.md           Landing page. Overview of both agents, what they require, links to all files.
SULLIVAN.md         Full Sullivan prompt with setup context and design notes.
KELLER.md           Full Keller prompt with setup context and design notes.
SETUP.md            Step-by-step deployment instructions, written for screen reader users.
DESIGN.md           Instructional design rationale and academic citations.
BEST_PRACTICES.md   Forward-facing guide for building new agents in this tradition.
CONTRIBUTING.md     How to report problems, suggest changes, fork, and contribute.
LICENSE             MIT License. Copyright Jordan King.
CLAUDE.md           This file.
```

---

## The most important rule

**Do not modify the prompt text inside SULLIVAN.md or KELLER.md without explicit instruction.**

The prompt text appears inside fenced code blocks in those files. It has been carefully sized to fit within ChatGPT's 1,500-character-per-field limit. It has been tested for behavioral reliability in live video sessions. Every word is intentional.

If you are asked to edit these files, treat the prompt text as protected. Change only the surrounding documentation (overview, setup instructions, design notes) unless the user explicitly asks you to revise the prompt text itself. If you do edit prompt text, recount the characters afterward and confirm the field limits are not exceeded.

---

## Character limits

Each ChatGPT custom instruction field accepts approximately 1,500 characters. The four prompt sections in this repository are sized accordingly:

- Sullivan Custom Instructions: 1,472 characters
- Sullivan More About You: 1,492 characters
- Keller Custom Instructions: 1,474 characters
- Keller More About You: 1,479 characters

If you are asked to write a new agent following the patterns in this repository, verify character counts before finalizing. Do not exceed 1,500 characters per section. Count the actual text that will be pasted into ChatGPT — not the surrounding markdown.

To count characters in a prompt section, use the text inside the code block only, not the label line or the code fence markers.

---

## Accessibility requirements

This repository is designed to be usable with a screen reader. All documentation files must meet the following requirements:

- Use plain prose and numbered or bulleted lists. No tables that convey information available only visually.
- No images, diagrams, or screenshots anywhere in the repository.
- Headings must be hierarchical and meaningful — they are navigation landmarks for screen reader users.
- All links must use descriptive anchor text. Do not use "click here" or "read more" as link text.
- Code blocks are acceptable and screen-reader readable. Use them for prompt text so it is clearly delimited.
- Do not use ASCII art, emoji sequences, or visual formatting that depends on character alignment.

If you are asked to add documentation, write to these standards. If you are asked to review existing documentation for accessibility, check against this list.

---

## Tone and voice

The documentation in this repository uses a consistent voice:

- Plain, direct, and specific.
- No marketing language, no hype, no exaggerated claims about what the agents can do.
- Honest about limitations. The design documentation names known gaps explicitly.
- Respectful of the user community. This project serves blind and low-vision users; the documentation should reflect that this is a community of people with full lives, not a problem to be solved.
- Academic citations are used in DESIGN.md where claims are grounded in instructional design literature. Do not add citations that are not accurate and verifiable.

Do not add enthusiasm language ("This amazing tool will transform your experience!"), hedging language that undermines utility ("This might work but results may vary"), or condescending language toward people with disabilities.

---

## What the two-field architecture means

Both Sullivan and Keller split their instructions across two fields. This is a load-bearing design decision, not a formatting convention.

**Field 1 (Custom Instructions):** Establishes the agent's identity, purpose, knowledge base, style, and limits. Tells the model what kind of mind it is bringing to the task.

**Field 2 (More About You):** Establishes the agent's attention structure — what it notices first, how it sequences description, when it resets, how it responds to user direction. Tells the model how to look.

If you are asked to help write a new agent, preserve this separation. Do not collapse both fields into one, even if the content would fit. The separation between identity and attention is what makes these agents behaviorally reliable in live, unscripted conditions.

---

## What these agents are not

Sullivan and Keller are not general-purpose assistants. They are not navigation tools. They are not safety tools. They are not replacements for screen readers, white canes, guide dogs, or specialized accessibility applications.

Do not add navigation instructions, hazard detection, route guidance, or object identification in the navigation sense to either agent's prompt. This is not a limitation to be overcome — it is a scope decision that makes the agents more useful within their defined purpose.

---

## If you are asked to write a new agent

Read BEST_PRACTICES.md before writing. It contains the full design guidance for this style of agent, including:

- How to write the role statement
- How to design the attention sequence
- How to handle color translation for nonsighted users
- How to describe people without inference
- How to handle ambiguity
- Camera movement rules
- Pacing and output rhythm
- Character limit discipline
- A testing checklist

New agents should follow the same two-field architecture and meet the same accessibility standards as the existing documentation.

---

## If you are asked to update the SETUP.md

The setup guide is the most accessibility-critical file in the repository. It is written specifically for screen reader users. Every instruction describes the action directly without reference to visual appearance.

When editing SETUP.md:
- Do not add screenshots or instructions that reference screen layout.
- Do not use directional language ("the button on the right," "the icon at the top").
- Do not assume the user can see the interface. Every step must work for someone navigating entirely by audio.
- If ChatGPT's interface has changed and steps need updating, describe the new navigation path in the same plain, sequential style as the existing steps.

---

## Cross-file links

All internal links in this repository use filenames only (e.g., `SETUP.md`, not `./SETUP.md` or a full URL). This is consistent with GitHub's markdown rendering. Do not change link format.

If you add a new file, add a link to it from README.md. If you add a file that is relevant to the design rationale, also link it from DESIGN.md or BEST_PRACTICES.md as appropriate.

---

## License

MIT License. Copyright Jordan King. Do not change the license type or the copyright holder without explicit instruction.
