# Colum-BUS

A small arcade webpage with three mini-games and a Magic 8 Ball, built in a single afternoon as an exercise in vibe-coding: how much of a working, playable thing can you ship if you let AI handle the scaffolding and you stay in the driver's seat for taste and judgment?

The answer turned out to be: a full arcade, three games, an 8 Ball, and a clear bug list. Worth an afternoon.

## What's in it

Three mini-games and a Magic 8 Ball. Beat all three games to unlock [TODO: add what gets unlocked].

The games are deliberately bite-sized. You're not here to grind, you're here to mess around for five minutes between meetings and feel like you did something fun on the internet.

## How it was built

Vibe-coding, but the honest version: AI did the typing, I did the deciding.

- **Gemini** carried most of the load: drafting the HTML and JavaScript for each game, generating the assets, wiring up the UI.
- **Cursor.ai** for in-editor refinements and quick fixes.
- **ChatGPT** for the occasional second opinion when something wasn't working.

The original concept conversation is here: https://gemini.google.com/share/e11c8c86dccc

What this stack does not do is hand you a finished product. Plenty of the time was spent reading what got generated, going "no, the cube should not float off the screen, why is the cube floating off the screen", and patching it by hand. The interesting bit of vibe-coding is not the prompting; it's the editing pass after.

## Play it

[[Game link](https://harsh-a-vardhan.github.io/colum-bus/)]

## Source

This repo. Open the HTML files locally and play, no build step.

## Why bother

Two reasons, plus a small one.

The serious reason: I wanted to see how far you can get on a creative project in a fixed time budget if you let multiple AI tools each do what they're best at. Gemini for breadth, Cursor for editor-context fixes, ChatGPT for sanity checks. The conclusion: you can get pretty far, but the polish is yours, no model is going to make the buttons feel right.

The less serious reason: I wanted a Magic 8 Ball on the internet that I made.

The small reason: it was a fun afternoon.
