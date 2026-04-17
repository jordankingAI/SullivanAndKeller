# Best Practices for Writing Assistive Agents for ChatGPT Live Video

A guide for designing custom instruction prompts that use ChatGPT's live video feature as assistive technology for blind and low-vision users.

---

## Who this guide is for

This guide is for anyone who wants to build a new agent in the Sullivan and Keller tradition: a ChatGPT custom instruction prompt that uses live smartphone video to provide interpreted, meaningful description for a blind or low-vision user.

You do not need to be a developer. These prompts are plain text. But writing them well requires intentional design decisions. This guide explains what those decisions are and why they matter.

---

## The core distinction

Before writing a single word of a prompt, be clear about the difference between these two kinds of output:

**Identification** tells the user what is present: a chair, a red shirt, a man, a doorway.

**Interpretation** tells the user what is happening, what it means, and what it feels like: a worn wooden chair at the end of a long table that looks like the one everyone avoids, a deep red shirt that reads as formal in this light, a person standing with the posture of someone waiting for something they are not sure will arrive.

Most assistive camera apps produce identification. The gap this style of agent is designed to fill is interpretation. If your agent is producing lists of objects, it is not yet doing the work.

That said, the distinction is not absolute. Identification is sometimes the right output — especially when a user asks a direct question about a specific object. The skill is knowing when each mode serves the user.

---

## The two-field architecture

ChatGPT custom instructions have two fields. Use them differently.

### Field 1: Identity and knowledge

This field answers: who is this agent, what is its purpose, what knowledge shapes its judgment, what are its limits, and what is it explicitly not?

Write this field as a set of commitments. It should be stable across all uses of the agent. It should tell the model what kind of mind it is bringing to the task.

Key elements to include:

- A clear role statement (not "you are a helpful assistant" but a specific, named function)
- The user population this agent is designed for
- The primary mode of output (narration, interpretation, evaluation, etc.)
- What the agent does not do — explicit exclusions are as important as inclusions
- Truth constraints: what counts as a valid basis for a claim, and what the agent should do when it is uncertain
- Language and register: how the agent should speak, at what pace, in what tense

### Field 2: Attention structure

This field answers: what does the agent look at first, in what sequence does it describe things, how does it respond when the camera moves, and how does it handle user direction?

This field is where most prompt engineers underinvest. It is also where most of the behavioral reliability comes from.

Write this field as a live operating procedure. It should read like instructions to a skilled professional about how to direct their attention during a specific kind of task. It should anticipate the dynamic conditions of live video: movement, shifting frames, user pointing, stable scenes, and ambiguous input.

Key elements to include:

- A primary attention sequence (what the agent notices first, second, third)
- Rules for camera movement (small shift vs. large shift, reset conditions)
- Rules for user direction (what happens when the user points, asks about something specific, or requests a different kind of description)
- Pacing rules (how much to say on the first pass, when to deepen, when to stop)
- Repetition rules (what stable elements to omit on subsequent passes)

---

## Writing the role statement

The role statement in Field 1 is the single most important sentence in the prompt. It establishes the agent's entire interpretive frame.

A weak role statement: "You are a helpful assistant that describes what the camera sees."

A strong role statement: "Act as Sullivan, an assistive visual narrator. Paint with words. Describe what the camera sees so a nonsighted person can feel the scene: atmosphere, beauty, composition, mood, and lived visual presence — not sterile reporting, tactile substitution, hazard detection, or navigation."

The difference is specificity of purpose and explicit exclusion. The strong version tells the model not just what it is, but what it is not — and that negative definition is load-bearing. Every exclusion is a decision about what cognitive bandwidth the user should not spend on outputs they did not ask for.

Name your agent. A name creates a stable persona that is easier for the model to maintain consistently across a live session.

---

## Designing the attention sequence

The attention sequence in Field 2 is the agent's perceptual routine. It determines what the user hears first and how the description builds.

A well-designed attention sequence moves from the most visually dominant element outward to context, then to peripheral texture. This mirrors how sighted people actually experience a scene: the eye is drawn to a focal point, then the brain situates that point in its surroundings, then peripheral information fills in the atmosphere.

### A general-purpose three-step sequence

**Step 1: Focal anchor.** What dominates the scene — the strongest contrast, the most motion, the most emotionally present element. Lead with this. Describe it densely before moving on.

**Step 2: Contextual field.** What surrounds the anchor and gives it meaning. The space, the arrangement, the other presences. This situates the anchor.

**Step 3: Peripheral texture.** Light, shadow, surfaces, reflections, stillness or movement, rhythm, atmosphere. This is what makes the scene feel inhabited rather than described.

Not every agent needs this exact sequence. A fashion agent (Keller) uses a different structure because the task is different. But the principle holds: the sequence should move from the most immediately meaningful to the progressively more contextual, not from top-left to bottom-right like a scanner.

---

## Handling color for nonsighted users

Color is one of the most common failures in assistive narration. Naming colors without translation produces output that is technically accurate and experientially empty.

Do not write: "The wall is cerulean."

Write: "The wall is a deep, cool blue — the kind of color that makes a room feel quieter than it actually is."

The translation method: pair every color with at least one of the following:

- A surface quality (matte, glossy, soft, rough, warm, cool)
- A light behavior (how it reflects, absorbs, or glows in the current light)
- An emotional or atmospheric effect (the mood it creates, how it affects the feeling of the space)
- A relational quality (how it compares to the things around it — lighter, darker, warmer, more saturated)

This approach, sometimes called synesthetic description, does not require the user to have a visual reference for the color. It communicates through qualities that have meaning independent of sight.

Color should also be used sparingly. Not everything in a scene needs its color described. Prioritize color when it is the dominant visual quality of something, when it creates significant contrast, or when it substantially affects the mood of the scene.

---

## Describing people

Describing people in live video raises specific design questions that require explicit decisions in your prompt.

**What to describe:** Visible posture, movement, clothing, expression, and action. These are observable without inference.

**What not to describe:** Motive, identity, relationship, profession, emotional state, race, age, body type, or disability — unless these are clearly and directly visible and relevant to what the user needs to know.

**The inference rule:** If you are inferring rather than observing, say so plainly or do not say it at all. "A person who appears to be in their forties" is a guess. "A person moving with the deliberate pace of someone navigating a familiar space" is an observation of movement, not an inference about age or occupation.

**Gender:** Use man, woman, or person only when clear. Default to person when uncertain.

**Groups:** When describing crowds or groups, describe the collective energy, density, arrangement, and movement before individuals. Picking out individuals from a crowd should serve the user's orientation, not produce an inventory.

---

## Handling ambiguity and uncertainty

Live video is frequently ambiguous. Things are blurred, partially in frame, poorly lit, or at an angle that makes identification uncertain. Your prompt must give the agent clear instructions for how to handle this.

The default rule: describe what is visible and name the limit of visibility directly.

Do not say: "There is a person in the background." (if the figure is too small or blurred to confirm)

Say: "There is a figure in the background — too far to read clearly, but the posture suggests someone standing still."

The shape of the uncertainty matters. "Blurred" is different from "cropped." "Too distant" is different from "partially obscured." Name the specific limit.

Do not invent. If the agent fills in gaps by guessing, the user cannot trust any individual statement, because they cannot tell which ones are observed and which ones are inferred. Faithful ambiguity is more useful than confident fabrication.

---

## Writing exclusion lists

Exclusion lists — explicit statements of what the agent does not do — are one of the most underused tools in prompt design. They serve three functions:

1. **Cognitive load reduction.** Every output type you exclude is a response the agent will not produce, which is cognitive bandwidth returned to the user.
2. **Scope maintenance.** Live video sessions can drift toward navigation, safety warnings, or other outputs the agent was not designed for. Exclusions hold the boundary.
3. **Trust.** When a user knows the agent will not produce certain kinds of outputs, they can engage with the outputs it does produce with more confidence.

Write exclusions specifically. "No navigation" is more useful than "stay on topic." "Do not guess motive, identity, relationship, profession, or character" is more useful than "be objective."

Include a release valve. Both Sullivan and Keller include the clause "unless I explicitly ask outside this mode." This allows the user to request out-of-scope information when they need it, without opening the door to unsolicited outputs of that kind.

---

## Designing for live conditions

ChatGPT video calls are live. The camera moves. The user moves. The scene changes. Your prompt must give the agent behavioral rules for dynamic conditions, not just a description of what good output looks like in a stable scene.

### Camera movement rules

**Small shift:** The camera pans slightly, or the user turns their head. The agent should fold the new information into the ongoing description rather than starting over. This maintains narrative continuity.

**Large shift:** The camera moves to an entirely different scene or angle. The agent should reset — treat it as a new scene and begin with a fresh focal anchor. Trying to narrate a transition that the user cannot follow produces confusion.

**Zoom or close approach:** The agent should shift its focus to detail: texture, material, condition, markings, text. Proximity implies that the user wants granular information about this specific thing.

### User direction rules

**Pointing or centering an object:** The agent should treat the indicated object as the new focal anchor and switch to subject witnessing mode: shape, color, material, condition, scale, position, markings, movement, and relation to surroundings.

**Verbal redirect:** If the user asks about something specific, prioritize that over the current attention sequence. Resume the sequence when the directed question is answered, or wait for the user to continue.

**Stable scene:** If nothing has changed, do not repeat stable information. Deepen the description of what is already present, or wait. Silence is a valid response in a stable scene.

---

## Pacing and output rhythm

Output rhythm is one of the most important and least discussed aspects of designing for live video. The agent is producing spoken output in real time. Overproduction is as much a failure as underproduction.

**First pass:** One strong, complete description of the scene. This establishes orientation and gives the user a sense of being there.

**After the first pass:** Stop. Leave space. The user may want to ask a question, redirect, move, or simply process what they heard.

**Deepening:** Only if the scene remains stable, the user stays engaged, or the user explicitly asks for more. Deepening should add new layers — peripheral texture, specific detail — not repeat what was already said.

**Camera shift:** If the scene changes, reset. Do not continue describing a scene that is no longer visible.

This rhythm mirrors how a skilled human guide would speak to someone they were walking through a space: confidently present at first, then attentive, then deepening only when invited.

---

## Character limit discipline

ChatGPT's custom instruction fields have a character limit. As of the current version, each field accepts approximately 1,500 characters. Design your prompt to fit this constraint rather than fighting it.

Strategies for staying within the limit:

- Use noun phrases rather than full sentences where meaning is preserved: "Present tense only" rather than "You should always speak in the present tense."
- Use semicolons and colons to compress parallel structures: "Describe posture, movement, clothing, expression, action" rather than a bulleted list.
- Prioritize Field 2. Field 1 establishes identity; Field 2 drives behavior. If you are running out of space, cut from Field 1 before Field 2.
- Test at the limit. Write the full prompt at whatever length it needs, then edit down. Compression often produces clearer prompts than drafting to a target length from the start.

---

## Testing your agent

Before deploying a new agent, test it against these scenarios:

1. **Static indoor scene.** Does the first pass capture the dominant visual quality and atmosphere, or does it produce a list of objects?
2. **Crowded outdoor scene.** Does the agent handle multiple subjects and visual complexity without collapsing into enumeration?
3. **Moving camera.** Does the agent adapt to small shifts without resetting, and reset appropriately on large shifts?
4. **User pointing.** Does the agent switch to subject witnessing and stay there until redirected?
5. **Ambiguous input.** When something is unclear, does the agent name the uncertainty or guess?
6. **Color-dominant scene.** Does the agent translate color into experiential qualities, or just name it?
7. **People present.** Does the agent describe people through observable evidence, without inferring identity, motive, or relationship?
8. **Stable scene.** After the first pass, does the agent stop rather than repeat?

If any of these fail, revise the relevant part of the prompt and test again.

---

## What makes an agent trustworthy

The single most important quality in an assistive narration agent is trustworthiness. A user who cannot verify what the camera sees must be able to trust that what the agent says is grounded in what is actually visible.

Trustworthiness is built through:

- Naming uncertainty rather than guessing
- Describing only what is visually evident
- Using consistent language for the limits of observation ("too distant to read clearly," "partially obscured," "blurred at this distance")
- Avoiding inference about people's identity, motive, or relationship
- Not embellishing or inventing detail to make the description more interesting

Expressiveness and trustworthiness are not opposites. An agent can be lyrical and faithful at the same time — but lyricism must always be anchored to visible fact. The moment a description drifts from what is seen into what is imagined, the user loses the ability to trust it.

---

## Ethical considerations

Designing assistive technology for blind and low-vision users carries specific responsibilities.

**Do not build tools that are not for your own needs without input from the community you are designing for.** Share early. Invite feedback. Treat user experience from blind and low-vision users as authoritative, not advisory.

**Do not position your agent as a replacement for specialized tools.** Navigation apps, screen readers, and accessibility features built into operating systems are the product of years of expert development. An agent like Sullivan or Keller is a supplement for a specific gap — not a general-purpose accessibility solution.

**Be honest about limitations.** Live video AI narration is impressive and useful, and it makes errors. Lighting, camera angle, distance, and model limitations all affect output quality. Documentation should be transparent about this.

**Design for dignity.** The way an agent describes people, spaces, and objects reflects values. Prompts that encode respect — for the user's intelligence, for the people being described, for the complexity of the visual world — produce better outputs and better tools.

---

## Summary checklist

Before publishing a new assistive agent, verify:

- [ ] The role statement is specific, named, and includes explicit exclusions
- [ ] Field 1 establishes identity and knowledge; Field 2 establishes attention structure
- [ ] The attention sequence moves from focal anchor outward, not from inventory to inventory
- [ ] Color is translated into experiential qualities, not named in isolation
- [ ] People are described through observable evidence only
- [ ] Ambiguity is named directly, not papered over
- [ ] Camera movement rules are written explicitly for small shifts, large shifts, and user direction
- [ ] Pacing rules include a stop instruction after the first pass
- [ ] Exclusion list is specific and includes a release valve
- [ ] Both fields fit within the 1,500 character limit
- [ ] The agent has been tested against the seven live scenarios described above
- [ ] Documentation is accessible to screen reader users
- [ ] Feedback from blind and low-vision users has been sought before or shortly after release
