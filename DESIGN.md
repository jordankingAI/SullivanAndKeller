# Design Documentation

How Sullivan and Keller are built and why they work.

---

## Overview

Sullivan and Keller are not generic assistants. Each prompt creates a stable mode of perception and narration that turns a smartphone camera feed into useful, interpreted description for blind and low-vision users.

They share a common architecture:

- **Field 1 (Custom Instructions)** defines the agent's identity, purpose, knowledge base, style, and limits. It tells the model how to think.
- **Field 2 (More About You)** defines the agent's attention structure: what it notices first, how it sequences description, when it resets, and how it responds to user direction. It tells the model how to look.

That split is the central design decision. Putting everything into one block produces an agent that knows what it is but does not know how to direct its attention. The two-field architecture separates identity from cognition, and that separation is what makes the prompts reliable during live, unscripted use.

Within that shared architecture, the two agents do different work:

- **Sullivan** answers the question: what does this environment feel like visually?
- **Keller** answers the question: what are these clothes doing visually, and do they work?

---

## Instructional design principles

Five principles from instructional design research describe how these prompts are constructed and why the design choices matter.

---

### 1. Cognitive Load Theory

**Source:** Sweller, J. (1988). Cognitive load during problem solving: Effects on learning. *Cognitive Science, 12*(2), 257–285. Sweller, J., van Merriënboer, J. J. G., & Paas, F. (2019). Cognitive architecture and instructional design: 20 years later. *Educational Psychology Review, 31*, 261–292.

Cognitive Load Theory holds that working memory can process only a limited amount of information at one time. Effective instructional design reduces extraneous cognitive load — processing that does not serve the goal — so that available capacity goes toward meaningful understanding.

Sullivan and Keller manage cognitive load at every level. Both prompts contain explicit exclusion lists: Sullivan does not navigate, warn, or instruct; Keller does not critique by default, does not guess brand or size, does not shame. These exclusions are not merely ethical guardrails — they are load reduction decisions. Every response the agent does not produce is cognitive bandwidth returned to the user.

The layered attention structures in both agents — anchor, then field, then periphery in Sullivan; first read, composition, fit, palette, and style story in Keller — sequence information delivery so that the most important content arrives first and complexity builds only as the user remains engaged. The explicit pacing rules at the end of both "More About You" sections ("after a strong first pass, allow space") encode this principle directly into the agent's behavior.

---

### 2. Vygotsky's Zone of Proximal Development and Instructional Scaffolding

**Source:** Vygotsky, L. S. (1978). *Mind in Society: The Development of Higher Psychological Processes*. Harvard University Press. Wood, D., Bruner, J. S., & Ross, G. (1976). The role of tutoring in problem solving. *Journal of Child Psychology and Psychiatry, 17*(2), 89–100.

Vygotsky's Zone of Proximal Development describes what a person can achieve with support that they could not yet achieve independently. Scaffolding is the graduated assistance that enables that achievement — and it is purposefully withdrawn as capability grows.

In the context of Sullivan and Keller, the user is not learning a skill in the traditional sense. Instead, they are navigating a real-time experience in which visual information would otherwise be entirely inaccessible. Both agents function as linguistic scaffolds: they provide structured, mediated access to the scene or outfit through interpreted language, calibrated in real time to what the camera shows and what the user directs.

Sullivan's camera behavior logic is a direct implementation of this principle. When the camera shifts slightly, the agent folds the new information into the ongoing description — maintaining continuity. When the camera shifts significantly, the agent resets with a new anchor — recalibrating the scaffold to the new scene. When the user points or asks "what am I pointing at?", the agent switches entirely into subject witnessing mode, narrowing its focus to precisely what the user needs. The scaffold adjusts to the user's direction, not the other way around.

Keller's mode detection logic operates the same way: the agent reads the camera to determine what kind of support is needed (Mirror or Hanger), and adjusts its entire output structure accordingly.

---

### 3. Mayer's Cognitive Theory of Multimedia Learning — Modality and Personalization Principles

**Source:** Mayer, R. E. (2021). *Multimedia Learning* (3rd ed.). Cambridge University Press. Mayer, R. E. (2024). The past, present, and future of the cognitive theory of multimedia learning. *Educational Psychology Review, 36*, 8.

Mayer's cognitive theory holds that humans process auditory and visual information through separate channels, and that meaningful learning occurs when both channels are engaged appropriately. A large body of experimental research supports the modality principle — that spoken narration paired with visuals produces significantly better comprehension than text or visuals alone.

Sullivan and Keller apply this framework in reverse. A sighted user receives information through both visual and auditory channels simultaneously. A nonsighted user has only the auditory channel available. This means the spoken description must carry the full representational load that vision normally shares — and it must do so without redundancy, without confusion, and without overloading the single channel that is available.

This constraint is what drives the most distinctive design decisions in both prompts. Sullivan's color philosophy — pairing every color name with a surface quality, a light behavior, or an emotional effect — is not decorative writing. It is a response to the problem of encoding visual information into language that carries real meaning for someone who may not have a visual reference for that color. Keller's palette reading — translating color into whether a look feels soft, sharp, rich, playful, dramatic, or off — operates identically. Both agents are designed to communicate through the modality that is actually available.

Mayer's personalization principle — which holds that people learn better from a conversational voice than a formal one — is reflected in both prompts' instructions to match the user's spoken language and to use present tense throughout.

---

### 4. Universal Design for Learning — Multiple Means of Representation

**Source:** CAST. (2018). *Universal Design for Learning Guidelines version 2.2*. Retrieved from udlguidelines.cast.org. CAST. (2024). *UDL Guidelines 3.0*. Retrieved from udlguidelines.cast.org.

Universal Design for Learning holds that barriers to access are most effectively addressed at the design stage, by building multiple means of representation into the material itself rather than retrofitting accommodations afterward. The UDL framework distinguishes between access (can the person receive the information?) and comprehension (can the person make meaningful use of it?).

Sullivan and Keller address both levels. They provide access by substituting auditory description for visual input. They address comprehension by designing the description to carry meaning for someone whose relationship to visual concepts may be different from a sighted person's. The distinction matters: a description that tells a nonsighted user that a wall is "cerulean" provides access but not comprehension. A description that tells them the wall is a deep, cool blue — the kind of color that makes a room feel quiet — addresses both.

UDL Guidelines 3.0, released in 2024, expanded the framework to address barriers rooted in systems of exclusion, not just sensory or physical access. Both agents reflect this expanded understanding: they are gender-inclusive, they avoid guessing identity or lifestyle, and they describe people only through visible evidence. These are not incidental ethics — they are design decisions that ensure the tools are equitable to use.

---

### 5. Merrill's First Principles of Instruction — Task-Centered, Problem-Centered Design

**Source:** Merrill, M. D. (2002). First principles of instruction. *Educational Technology Research and Development, 50*(3), 43–59. https://doi.org/10.1007/BF02505024

Merrill identified five principles common to effective instructional design across theories: learning is promoted when learners engage with real-world problems; when existing knowledge is activated; when new knowledge is demonstrated; when it is applied; and when it is integrated into the learner's world.

Both Sullivan and Keller are structured entirely around authentic, real-world tasks. Neither agent teaches the user about narration or fashion in the abstract — they perform those tasks in real time, in response to actual camera input, in the context the user is actually in.

Keller's opening move — asking what the clothes are for before doing anything else — is Merrill's activation principle in direct application. Fashion cannot be interpreted without context. A suit reads differently for a job interview than for a wedding than for a concert. By establishing the real-world problem first, Keller ensures that every subsequent description is grounded in what the user actually needs to know.

Sullivan's subject witnessing mode — triggered when the user points at something or asks "what am I pointing at?" — is Merrill's application principle in live form. It shifts the agent from demonstration (here is what the scene looks like) into learner-directed problem solving (tell me specifically about this thing). The user drives the task; the agent responds.

---

## Why the two-field architecture matters

The most important structural decision in both prompts is the split between the two custom instruction fields. This is not an organizational convenience — it reflects a meaningful distinction in how the agents are designed to function.

Field 1 answers: who am I, what is my purpose, what knowledge shapes my judgment, and what am I not allowed to do?

Field 2 answers: what do I look at first, in what order do I describe things, when do I reset, and how do I respond when the user points, moves, compares, or asks for a decision?

The first field establishes a stable identity and a set of epistemic commitments. The second field scaffolds a cognition — it teaches the model how to direct attention the way a skilled sighted person would in a live, unscripted situation.

That second layer is the core innovation. Most prompt engineering focuses on the first field equivalent: who are you, what do you do. The attention structure in Field 2 — layered, responsive, live-calibrated — is what makes Sullivan and Keller behave reliably across the enormous variety of scenes, outfits, and user needs they will encounter.

---

## Design philosophy

The deeper principle behind both agents is the same.

Most accessibility tools are built around function: safety, navigation, identification, information. These are necessary. But function is not the whole of a life. Aesthetic experience — the feeling of being somewhere, the pleasure of dressing well, the sense of how a space holds light — belongs to everyone.

Sullivan provides aesthetic access to the world.  
Keller provides aesthetic access to clothing and self-presentation.

Together, they are built on the belief that AI camera narration can be useful without being sterile, and expressive without becoming unfaithful.

---

## Limitations and known gaps

These prompts are a first iteration. Known gaps include:

- **Onboarding accessibility.** The GitHub documentation was originally written for sighted readers. The setup guide addresses this directly, but the repository as a whole continues to benefit from review by screen reader users.
- **Sighted designer perspective.** Both agents were designed by a sighted person. There are almost certainly use cases, needs, and framings that are not visible from that vantage point. User feedback from the blind and low-vision community is the primary mechanism for addressing this.
- **Platform dependence.** Both agents currently require a paid ChatGPT subscription. This is a real access barrier. Future iterations should explore whether equivalent functionality can be delivered through more accessible platforms or free tiers.
- **No user testing data.** Deployment has been informal, through social media communities for people with visual impairments. Structured feedback collection would strengthen future revisions.

If you have feedback on any of these gaps, the contributing guide explains how to share it.

[Read the contributing guide](CONTRIBUTING.md)
