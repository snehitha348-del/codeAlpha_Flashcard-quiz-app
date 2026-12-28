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


