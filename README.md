# Socratic Studio — A Tutor That Only Asks Questions

A browser-only learning app inspired by Jane Street's Socratic Tutor skill. It teaches exclusively by asking concise, guiding questions — never handing you the direct answer.

Built for Pollinations Quest [#23941](https://github.com/pollinations/pollinations/issues/23941).

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

## Live Demo
https://robloxscripter23.github.io/socratic-question-tutor/

## Features
- **Strict question-only tutoring**: System prompt enforces concise guiding questions at Beginner, Intermediate, or Deep Dive difficulty.
- **Stuck & Mastery buttons**: Request a simpler analogy question or a synthesis test question anytime.
- **Saved sessions & Markdown export**: Stored locally in `localStorage`.
- **Pollinations Pay (`<polli-connect>`)**: Sign in with your own Pollinations account; defaults to `openai/gpt-5.4-nano` (quest credit eligible). Optional paid model (`google/gemini-3.7-flash`) is clearly labeled.
- **Zero backend & XSS-safe**: Runs completely in the browser with `textContent` rendering and `gen.pollinations.ai` as the only backend.
