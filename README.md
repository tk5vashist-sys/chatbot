# 🤖 Simple Python Chatbot

A basic chatbot built using Python that responds to user inputs with predefined replies.

---

## 📌 Features

* Responds to common messages like:

  * Hello
  * How are you
  * Name
  * Bye
* Uses random responses for variety
* Handles unknown inputs with default replies
* Runs in a continuous loop until user exits

---

## 🛠️ Technologies Used

* Python 🐍
* `random` module

---

## 📂 File Structure

```
Chatbott.py
README.md
```

---

## ▶️ How to Run

1. Make sure Python is installed on your system.
2. Open terminal or command prompt.
3. Run the file:

```
python Chatbott.py
```

4. Start chatting with the bot!

---

## 💬 How It Works

* The chatbot checks user input against predefined keywords.
* If a match is found, it gives a random response from the list.
* If no match is found, it returns a default response.

---

## 🧠 Predefined Commands

| User Input  | Bot Response Example     |
| ----------- | ------------------------ |
| hello       | Hi there! / Hello!       |
| how are you | I'm fine! / Doing great! |
| name        | I am your chatbot!       |
| bye         | Goodbye! / Take care!    |

---

## 💡 Example

```
🤖 Chatbot: Hello! Type 'exit' to quit.

You: hello
🤖 Chatbot: Hi there!

You: how are you
🤖 Chatbot: Doing great!

You: what is your name
🤖 Chatbot: I am your chatbot!

You: exit
🤖 Chatbot: Goodbye!
```

---

## ✨ Future Improvements

* Add more intelligent responses (AI-based)
* Use NLP libraries like `nltk` or `spaCy`
* Add GUI using Tkinter
* Add voice input/output

