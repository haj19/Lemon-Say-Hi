# 🍋 Lemon Say Hi

A private family group chat. No phone number or email needed.

- Pick a name and colour, then create a family (you get a code) or join with a code.
- Send text, emoji and photos. Long-press your own message to delete it.
- Add to home screen to use it like an app.

## Setup
1. Paste your Firebase web config into `config.js`.
2. In Firebase: turn on **Authentication → Anonymous**, create **Firestore**, and paste `firestore.rules` into **Firestore → Rules → Publish**.
3. Turn on GitHub Pages (Settings → Pages → Deploy from branch `main`, folder `/`).

Anyone who knows the family code can read the chat, so keep the code in the family.
