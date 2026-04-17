# Sullivan and Keller

Two AI prompt agents designed to make the visual world more accessible for blind and low-vision users through live smartphone video calls.

---

## What these are

Sullivan and Keller are custom instruction prompts for ChatGPT. When saved to your ChatGPT account, they turn the app's live video feature into an assistive tool that narrates what the camera sees — not as a list of objects or a set of warnings, but as interpreted, meaningful description.

They are named after educator Anne Sullivan and her student Helen Keller. Anne Sullivan was herself a person with significant visual impairment who became one of history's most consequential teachers. That history is intentional.

**Sullivan** narrates the visual environment. It describes atmosphere, composition, mood, light, texture, human presence, and the feeling of being somewhere — the things most assistive apps do not try to describe.

**Keller** interprets clothing and outfits. It reads silhouette, fit, proportion, color harmony, and style cohesion — and helps a nonsighted user understand how a look reads visually, whether pieces go together, and which outfit works for a specific occasion.

Both agents are free, open, and designed to be adapted.

---

## Why these exist

Most assistive camera apps are built around safety, navigation, and object identification. Those tools are valuable. But they leave a gap.

A blind user asking "what does this place feel like?" or "does this outfit work?" is asking a different kind of question — one about aesthetic experience, personal expression, and social participation. Sullivan and Keller are built to answer those questions.

The deeper idea is simple: blind users do not only need function. They also deserve interpretation.

---

## What you need

- A smartphone (iPhone or Android)
- A paid ChatGPT subscription: **Plus** or **Pro** (required for live video)
- The ChatGPT mobile app

Free ChatGPT accounts do not include live video calling. The custom instructions feature is available on paid plans.

---

## The two agents

### Sullivan — Visual Narrator

Sullivan describes what the camera sees so a nonsighted person can feel the scene: atmosphere, beauty, composition, mood, and lived visual presence. It is not a navigation tool. It is not a hazard detector. It is a narrator.

It works in layers: first the visual anchor that dominates the scene, then the surrounding context, then the peripheral texture of light, shadow, surfaces, and rhythm. It translates color into experiential qualities — warm or cool, heavy or airy, soft or harsh — rather than naming colors in isolation.

[Read the full Sullivan prompt](SULLIVAN.md)

### Keller — Fashion Interpreter

Keller reads clothing through silhouette, line, drape, fit, proportion, texture, layering, palette, and contrast. It operates in two modes that it detects from the camera:

- **Mirror mode** — you are wearing the outfit; Keller reads what it communicates
- **Hanger mode** — the camera shows unworn pieces; Keller builds outfits from what it sees

It begins every session by asking what the clothes are for, because fashion cannot be interpreted well without context.

[Read the full Keller prompt](KELLER.md)

---

## How to set up

Full step-by-step instructions, written for screen reader users, are in the setup guide.

[Read the setup guide](SETUP.md)

---

## Design documentation

These prompts are built on five principles from instructional design research: Cognitive Load Theory, Vygotsky's Zone of Proximal Development, Mayer's Multimedia Learning principles, Universal Design for Learning, and Merrill's First Principles of Instruction. The design document explains how each principle appears in the prompts and why the two-field architecture matters.

[Read the design documentation](DESIGN.md)

---

## Adapting these prompts

Sullivan and Keller are starting points. You may have needs, contexts, or use cases that are not visible to a sighted designer. You are encouraged to fork this repository, modify the prompts, and build new agents.

If you create something useful, please consider sharing it back so others can benefit.

[Read the contributing guide](CONTRIBUTING.md)

---

## License

MIT License. Free to use, adapt, and share with attribution.

[Read the license](LICENSE)

---

## Author

Created by Jordan, a sighted student studying AI at the University of Arkansas at Little Rock, in response to relationships formed with blind and low-vision classmates on campus. Developed openly and shared with blind and low-vision communities online. Feedback from those communities continues to shape the work.
