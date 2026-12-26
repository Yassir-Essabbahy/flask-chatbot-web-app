# Flask Customer Support Chatbot

Python and Flask chatbot prototype with a web-based chat interface.

- Intent matching and automated responses
- JSON API and conversation sessions

## 💡 Features

* **Rule-Based & Intent Matching Flow**: Automatically identifies common customer support queries (account inquiries, pricing, store hours, technical support) and provides instant, formatted responses.
* **Flask REST API Backend**: Lightweight `/get_response` endpoint handling incoming messages with JSON payloads and error handling.
* **Modern Chat Messenger Interface**: Clean web chat interface with typing bubbles, auto-scrolling message feeds, and mobile responsiveness.
* **Session Persistence**: Maintains user context across conversation turns.

---

## 📁 Repository Structure

```
├── app.py              # Flask server, route controllers & response logic
├── requirements.txt    # Python dependencies
├── templates/
│   └── index.html      # Accessible chat interface markup
└── static/
    ├── style.css       # Chat widget styling & message bubble design
    └── script.js       # Asynchronous fetch requests & DOM message rendering
```

---

## 🚀 Setup & Execution

1. Clone repository:
   ```bash
   git clone https://github.com/Yassir-Essabbahy/Flask-Chatbot.git
   cd Flask-Chatbot
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Run the application:
   ```bash
   python app.py
   ```
4. Visit `http://127.0.0.1:5000` in your web browser.

---

## 👨‍💻 Author

**Yassir ESSABAHY** - Software & Game Developer  
* Portfolio: [yassir-essabbahy.cv](https://yassir-essabbahy.cv) | LinkedIn: [linkedin.com/in/yessir001](https://www.linkedin.com/in/yessir001/)
