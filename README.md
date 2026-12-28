# codeAlpha_Flashcard-quiz-app# 🃏 Flashcard Quiz

A simple, lightweight desktop flashcard app built with Python and Tkinter. Use it to study vocabulary, revise for exams, or memorise anything that fits into a question and an answer.

## 📖 About

Flashcards work best when you try to recall an answer before seeing it. This app shows you a question, lets you flip the card to check yourself, and asks whether you got it right. At the end of a round you see your score and can go back over just the cards you missed.

It's also a good beginner project for learning Tkinter, event handling and saving data with JSON.

## ✨ Features

- **Flip cards** by clicking to switch between question and answer
- **Self-marking** with "I got it" and "I missed it" buttons
- **Score tracking** with your progress shown on each card
- **Retry missed cards** at the end of a round
- **Shuffled order** so you don't just memorise the sequence
- **Custom cards** that are saved for your next session
- **No third-party packages** needed

## 🛠️ Requirements

- Python 3
- Tkinter (included with most Python installations)

On Ubuntu or Debian, you can install Tkinter with:

```bash
sudo apt install python3-tk
```

## 🚀 Getting Started

1. Download or clone this repository.
2. Open a terminal in the project folder.
3. Run the app:

```bash
python flashcard_quiz.py
```

On some systems, use `python3` instead.

## 🎮 How to Use

1. Read the question and think of your answer.
2. Click the card to reveal the correct answer.
3. Choose **I got it** or **I missed it**.
4. After the last card, check your score.
5. Click the card to retry missed cards, or to play again if you got them all.

Click **Add card** to create your own, or **Shuffle and restart** to begin a new round.

# 📁 Project Structure

```
├── flashcard_quiz.py   # Application code
├── flashcards.json     # Created when you add your first card
└── README.md
```

#Possible Improvements

- Edit and delete cards
- Organise cards into decks or subjects
- Import and export cards as CSV
- Keep a history of scores
- Add a dark mode
## CODE for this app
import json
import random
import tkinter as tk
from pathlib import Path
from tkinter import messagebox, simpledialog

SAVE_FILE = Path(__file__).with_name("flashcards.json")
STARTER_CARDS = [
    ["What is the capital of Japan?", "Tokyo"],
    ["What is 7 x 8?", "56"],
    ["Which planet is known as the Red Planet?", "Mars"],
]


class FlashcardApp:
    def __init__(self, root):
        self.root = root
        root.title("Flashcard Quiz")
        self.cards = self.load()

        self.status = tk.Label(root, font=("Arial", 12))
        self.status.pack(pady=10)
        self.card = tk.Button(root, font=("Arial", 18), width=28, height=7,
                              wraplength=360, command=self.flip)
        self.card.pack(padx=20)

        row = tk.Frame(root)
        row.pack(pady=10)
        self.wrong = tk.Button(row, text="I missed it", command=lambda: self.answer(False))
        self.right = tk.Button(row, text="I got it", command=lambda: self.answer(True))
        self.wrong.pack(side="left", padx=5)
        self.right.pack(side="left", padx=5)

        tk.Button(root, text="Add card", command=self.add_card).pack()
        tk.Button(root, text="Shuffle and restart", command=self.start).pack(pady=10)
        self.start()

    def load(self):
        if SAVE_FILE.exists():
            try:
                return json.loads(SAVE_FILE.read_text(encoding="utf-8"))
            except (OSError, ValueError):
                messagebox.showwarning("Flashcard Quiz", "Could not read saved cards.")
        return [card[:] for card in STARTER_CARDS]

    def start(self, cards=None):
        self.deck = list(cards or self.cards)
        random.shuffle(self.deck)
        self.index = self.score = 0
        self.missed = []
        self.flipped = False
        self.show()

    def show(self):
        done = self.index >= len(self.deck)
        state = "normal" if self.flipped and not done else "disabled"
        self.right.config(state=state)
        self.wrong.config(state=state)
        if done:
            self.status.config(text=f"You got {self.score} of {len(self.deck)}.")
            self.card.config(text="Click to retry missed cards" if self.missed
                             else "All correct! Click to play again")
        else:
            self.status.config(text=f"Card {self.index + 1} of {len(self.deck)}. Score: {self.score}")
            self.card.config(text=self.deck[self.index][1 if self.flipped else 0])

    def flip(self):
        if self.index >= len(self.deck):
            self.start(self.missed)
            return
        self.flipped = not self.flipped
        self.show()

    def answer(self, correct):
        if correct:
            self.score += 1
        else:
            self.missed.append(self.deck[self.index])
        self.index += 1
        self.flipped = False
        self.show()

    def add_card(self):
        question = simpledialog.askstring("Add card", "Question:")
        if not question:
            return
        answer = simpledialog.askstring("Add card", "Answer:")
        if not answer:
            return
        self.cards.append([question, answer])
        try:
            SAVE_FILE.write_text(json.dumps(self.cards), encoding="utf-8")
        except OSError:
            messagebox.showerror("Flashcard Quiz", "Could not save the card.")
        self.start()


if __name__ == "__main__":
    window = tk.Tk()
    FlashcardApp(window)
    window.mainloop()


