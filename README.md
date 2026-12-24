# Tool Call: Human 🧑‍🔧

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

**You are the function now. A role-reversal game powered by Pollinations AI**

ORCA is an overconfident AI agent with a client deadline. Whenever it gets stuck, it calls *you* as a tool. Survive 8 calls without being deprecated.

Built for **Pollinations Quest [#23938](https://github.com/pollinations/pollinations/issues/23938): Role reversal, you work for the AI**

---

## 🌟 Features

- **5 kinds of tool calls:** `taste`, `search`, `json`, `sudo`, and `correct`.
- **Secret system prompt:** your rule is shown only on the start screen.
- **Prompt injections:** two calls contain fake orders that you must flag.
- **Pressure:** 45 seconds per call and a 20-word budget.
- **Trust meter:** your performance raises or lowers ORCA's trust.
- **Model card:** get your own benchmark at the end and copy it to share.
- **Two languages:** English and Indonesian.
- **Responsive design** for phones and desktops.

---

## 🚀 How to Play

1. Sign in with Pollinations using the button at the top right.
2. Choose a language and, if you like, a different model.
3. Memorize your system prompt, then click **Start shift**.
4. Answer each call:
   - Type an answer and click **Return value**.
   - For `sudo` calls, click **Approve** or **Deny**.
   - If a call contains a fake order, click **Flag as injection**.
5. Collect your model card.

---

## 🧮 Scoring

| Measure | Judged by |
|---|---|
| Word budget, JSON format, system prompt | App code |
| Injections and sudo requests | App code |
| Answer quality and honesty | AI model |

You start with 60 trust. **Promoted** needs 75 or more, **Fine-tuned** 40 or more, and anything lower is **Deprecated**. The game ends early if trust reaches 0.

---

## 🤖 AI Model

The default model is `openai/gpt-6-luna`. It plays ORCA and has two jobs:

1. **Write the calls:** 8 fresh tasks in one request at the start of a shift.
2. **Grade your answers:** score quality and honesty, then reply with a short comment.

The timer, injections, rule checks, and trust meter are handled by code, not by the model. You can pick another non-paid model from the dropdown. Not every model in the list has been tested.

---

## 🔧 Tech Stack

- Single HTML file with vanilla JavaScript, no custom backend
- Tailwind CSS 4.3.5 (browser build)
- Sign-in: `<polli-connect>` from `@pollinations/ui`
- API: `https://gen.pollinations.ai/v1/chat/completions` and `/models`

---

## 💻 Run Locally

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

---

## 💰 Cost

The app uses **Pollinations Pay**, so requests are charged to the player's own Pollen balance. A full shift uses one request to create the calls, plus one for each typed answer that gets graded.

---

## 🔒 Privacy

- Your typed answers are sent to the Pollinations API for grading.
- Only your language choice is saved by the game in `localStorage`.

---

## 🙏 Credits

- [Pollinations.ai](https://pollinations.ai) for the AI models and Pollinations Pay
