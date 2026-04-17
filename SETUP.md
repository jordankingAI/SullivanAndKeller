# Setup Guide

How to install Sullivan or Keller in ChatGPT so they are ready every time you start a live video call.

This guide is written for screen reader users. It uses numbered steps, plain language, and no screenshots. Every instruction describes the action directly rather than referring to how something looks on screen.

---

## Before you begin

You will need:

1. A smartphone with the ChatGPT app installed
2. A paid ChatGPT subscription (Plus or Pro)
3. An active ChatGPT account logged in on your phone

The live video feature is not available on free ChatGPT accounts. If you are unsure which plan you have, open the ChatGPT app, navigate to your account or profile menu, and look for your plan name or subscription status.

---

## What custom instructions are

ChatGPT has a feature called custom instructions. It has two text fields:

- **Field 1** is labeled "What would you like ChatGPT to know about you?" This is where background information about you goes.
- **Field 2** is labeled "How would you like ChatGPT to respond?" This is where response behavior instructions go.

When you save text in these fields, ChatGPT applies them automatically at the start of every conversation — including live video calls. You do not need to paste the prompt each time.

Sullivan and Keller each use both fields. Field 2 contains the main prompt behavior. You can leave Field 1 as your own personal context, or leave it blank.

---

## Step 1: Open the ChatGPT app

Open the ChatGPT app on your smartphone. Make sure you are logged in to your paid account.

---

## Step 2: Navigate to your account settings

From the main screen of the app, navigate to the menu or account area. This is typically accessed through a button in the bottom navigation bar or a side menu. The exact location depends on your version of the app.

If you are using a screen reader, swipe through the navigation elements at the bottom of the screen until you find one labeled with your account name, a profile icon description, or a settings option.

Select that option to open your account or profile menu.

---

## Step 3: Find custom instructions

Inside your account or profile menu, look for an option labeled "Custom instructions." It may be listed under a section called "Settings" or directly in the menu.

Select "Custom instructions" to open the two-field editor.

---

## Step 4: Copy the prompt text

Before continuing, go to the prompt file for the agent you want to install:

- For Sullivan: [SULLIVAN.md](SULLIVAN.md)
- For Keller: [KELLER.md](KELLER.md)

Each file contains two clearly labeled sections:

- A section labeled "Custom Instructions" with a code block containing the Field 2 text
- A section labeled "More About You" with a code block containing additional Field 2 text

Both sections go into Field 2 together, one after the other. Copy all of the text inside the code blocks for both sections. Do not copy the label lines themselves ("Custom Instructions:" or "More About You:") — copy only the prompt text inside the code blocks.

If you are using a screen reader to read the GitHub page, the code block content will be read as plain text. You can select it and copy it the same way you would copy any text on a webpage.

---

## Step 5: Paste into Field 2

In the custom instructions editor, navigate to the second field: "How would you like ChatGPT to respond?"

Select that field and paste the text you copied. The combined text from both code blocks should fit within the field's character limit. If you receive an error saying the text is too long, check that you have not accidentally copied the label lines or repeated any section.

---

## Step 6: Fill in Field 1 (optional)

The first field, "What would you like ChatGPT to know about you?", is for personal context. You may leave it blank, or add a sentence about yourself — for example, your preferred language, your location, or any other context you want ChatGPT to have.

Sullivan and Keller are both designed to match the language you speak, so if you primarily speak a language other than English, you can note that here.

---

## Step 7: Save your custom instructions

After filling in the fields, find and activate the button to save your settings. It is typically labeled "Save" and is located at the bottom of the custom instructions editor.

Your custom instructions are now active. They will apply to every new ChatGPT conversation you start, including live video calls.

---

## Step 8: Start a live video call

To use Sullivan or Keller, start a new ChatGPT conversation and activate the live video feature.

In the ChatGPT app, look for a button or option to start a live or real-time session. This feature may be labeled "Advanced voice," "Live," or similar depending on your app version. From within that mode, look for an option to enable the camera.

Once the camera is active, the agent will begin responding based on what it sees.

For Sullivan: point your camera at your environment and the agent will begin narrating.

For Keller: point your camera at what you are wearing or at clothing items you want to evaluate. The agent will ask what the clothes are for before beginning its interpretation.

---

## Switching between Sullivan and Keller

Custom instructions apply globally — only one set is active at a time. To switch between Sullivan and Keller, return to the custom instructions editor and replace the text in Field 2 with the text from the other agent's file.

If you use both agents regularly, you may find it helpful to save each agent's text in a notes app on your phone so you can copy and paste quickly without returning to GitHub each time.

---

## Changing your custom instructions back

If you want to remove Sullivan or Keller and return to default ChatGPT behavior, return to the custom instructions editor and clear the text from Field 2. Save the empty field to restore default behavior.

---

## Troubleshooting

**The agent is not responding as described.**
Make sure you saved your custom instructions after pasting. Also confirm that you started a new conversation after saving — custom instructions do not apply retroactively to conversations that were already open.

**The text was too long to paste.**
Each prompt section is under 1,500 characters and the combined Field 2 text is designed to fit within ChatGPT's limit. If you receive a length error, check that you did not accidentally paste the same section twice or include the label lines.

**The agent is responding in the wrong language.**
Sullivan and Keller are both designed to match your spoken language. Speak to the agent in your preferred language and it should adjust. You can also add your language preference to Field 1.

**The live video feature is not available.**
Live video requires a paid ChatGPT subscription (Plus or Pro). If you do not see the option to start a live or real-time session, check your subscription status in your account settings.

**The agent is giving navigation or safety instructions instead of narration.**
Sullivan is not designed for navigation. If it is providing directions or hazard warnings, this may indicate that the custom instructions were not saved correctly, or that a previous instruction set is overriding the current one. Return to custom instructions, confirm the text is correct, and save again.

---

## A note on screen reader compatibility of this guide

This guide was written with screen reader users in mind. If you find any part of it difficult to navigate or understand with a screen reader, please open an issue in this repository or contact us through the contributing guide. Your feedback will be used to improve it.

[Read the contributing guide](CONTRIBUTING.md)
