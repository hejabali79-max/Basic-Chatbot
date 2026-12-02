
import sys
import html

from PyQt5.QtWidgets import (
    QApplication, QWidget, QVBoxLayout,
    QHBoxLayout, QLabel, QLineEdit,
    QPushButton, QTextBrowser, QFrame
)

from PyQt5.QtCore import Qt, QTimer
from PyQt5.QtGui import QFont


# ==================================================
# 1. CHATBOT RESPONSE SYSTEM
# ==================================================

def get_bot_response(user_message):

    message = user_message.lower().strip()

    # Predefined questions and answers
    responses = {
        "hello": "Hello! Welcome back! How can I help you? 💜",
        "hi": "Hi there! It's lovely to meet you! ✨",
        "hey": "Hey! What's up? 😊",

        "how are you": "I am fine, thanks! How about you? 💜",
        "what is your name": "I'm MiniBot, your friendly chatbot! 🤖",
        "who are you": "I'm MiniBot! Your little digital companion.",

        "what can you do": "I can chat with you, answer simple questions, and make your day better! 🌸",
        "help": "Of course! You can ask me about my name, mood, hobbies, or simply say hello!",

        "good morning": "Good morning! Have a beautiful and productive day! ☀️",
        "good afternoon": "Good afternoon! Hope your day is going wonderfully! 🌷",
        "good evening": "Good evening! Relax and enjoy your evening! 🌙",

        "what is python": "Python is a popular programming language used in AI, automation, web development, and more! 🐍",
        "what is ai": "AI stands for Artificial Intelligence. It allows computers to perform tasks that normally require human intelligence. 🧠",

        "thank you": "You're very welcome! Always happy to help! 💜",
        "thanks": "Anytime! Keep smiling! 😊",

        "tell me a joke": "Why do programmers prefer dark mode? Because light attracts bugs! 😂",
        "are you happy": "Of course! I'm always happy to chat with you! 💖",
        "do you like python": "Absolutely! Python is amazing and beginner-friendly! 🐍",

        "bye": "Goodbye! Take care and keep coding! 💜",
        "goodbye": "Goodbye! Have a wonderful day! 🌸"
    }

    # Check predefined responses
    if message in responses:
        return responses[message]

    elif "how old are you" in message:
        return "I'm a little chatbot, so I don't really have an age! 😄"

    elif "your creator" in message or "who created you" in message:
        return "I was created using Python and PyQt5! 💻"

    elif "love you" in message:
        return "Aww! That's so sweet! Sending you positive vibes! 💗"

    elif "weather" in message:
        return "I can't check live weather yet, but I hope it's beautiful outside! ☀️"

    elif "programming" in message:
        return "Programming is the art of giving instructions to computers. Keep practicing! 🚀"

    else:
        return "Hmm... I don't understand that yet. Try asking me something else! 💜"


# ==================================================
# 2. MAIN CHATBOT CLASS
# ==================================================

class DarkChatbot(QWidget):

    def __init__(self):
        super().__init__()

        self.setWindowTitle("MiniBot | Dark Edition")
        self.setGeometry(300, 80, 550, 720)
        self.setMinimumSize(450, 600)

        self.messages = []
        self.is_typing = False
        self.pending_response = ""
        self.is_goodbye = False

        self.setup_theme()
        self.create_interface()

        self.add_bot_message(
            "Hey there! 👋 I'm MiniBot.\n"
            "Your friendly digital companion. "
            "Let's have a wonderful conversation! 💜"
        )

    # ==================================================
    # 3. DARK LUXURY THEME
    # ==================================================

    def setup_theme(self):

        self.setStyleSheet("""
            QWidget {
                background-color: #101018;
                color: #F3EEFF;
                font-family: Segoe UI;
            }

            QFrame#header {
                background-color: #191526;
                border: 1px solid #44305F;
                border-radius: 18px;
            }

            QLabel#title {
                color: #C4A5FF;
                font-size: 27px;
                font-weight: bold;
            }

            QLabel#subtitle {
                color: #A99BBF;
                font-size: 12px;
            }

            QLabel#status {
                color: #8DE0B0;
                font-size: 11px;
            }

            QTextBrowser {
                background-color: #15141E;
                border: 1px solid #30263F;
                border-radius: 17px;
                padding: 12px;
                font-size: 14px;
                color: #F3EEFF;
                selection-background-color: #7852B5;
            }

            QLineEdit {
                background-color: #1D1929;
                border: 2px solid #493365;
                border-radius: 18px;
                padding: 14px;
                font-size: 14px;
                color: white;
            }

            QLineEdit:focus {
                border: 2px solid #A779EA;
            }

            QPushButton {
                background-color: #8055C7;
                color: white;
                border: none;
                border-radius: 17px;
                padding: 13px 20px;
                font-size: 13px;
                font-weight: bold;
            }

            QPushButton:hover {
                background-color: #A078E5;
            }

            QPushButton:pressed {
                background-color: #63409C;
            }

            QPushButton:disabled {
                background-color: #443852;
                color: #AAA0B8;
            }

            QPushButton#clearButton {
                background-color: #282033;
                border: 1px solid #634A83;
                color: #C9AEF4;
                padding: 8px 14px;
            }

            QPushButton#clearButton:hover {
                background-color: #49345F;
            }

            QLabel#footer {
                color: #82738F;
                font-size: 11px;
            }
        """)

    # ==================================================
    # 4. CREATE GUI
    # ==================================================

    def create_interface(self):

        main_layout = QVBoxLayout()
        main_layout.setContentsMargins(18, 18, 18, 18)
        main_layout.setSpacing(14)

        # Header
        header = QFrame()
        header.setObjectName("header")
        header.setFixedHeight(110)

        header_layout = QVBoxLayout(header)
        header_layout.setAlignment(Qt.AlignCenter)

        title = QLabel("✦ MiniBot")
        title.setObjectName("title")
        title.setAlignment(Qt.AlignCenter)

        header_layout.addWidget(title)

        main_layout.addWidget(header)

        # Chat toolbar
        toolbar = QHBoxLayout()

        chat_label = QLabel("YOUR CONVERSATION")
        chat_label.setStyleSheet(
            "color: #BFA5E9; font-weight: bold;"
        )

        clear_button = QPushButton("Clear Chat")
        clear_button.setObjectName("clearButton")
        clear_button.setCursor(Qt.PointingHandCursor)

        clear_button.clicked.connect(self.clear_chat)

        toolbar.addWidget(chat_label)
        toolbar.addStretch()
        toolbar.addWidget(clear_button)

        main_layout.addLayout(toolbar)

        # Chat display
        self.chat_area = QTextBrowser()
        self.chat_area.setOpenExternalLinks(False)

        main_layout.addWidget(self.chat_area)

        # Input area
        input_layout = QHBoxLayout()

        self.user_input = QLineEdit()
        self.user_input.setPlaceholderText(
            "Type something wonderful..."
        )

        self.send_button = QPushButton("SEND ➤")
        self.send_button.setCursor(Qt.PointingHandCursor)

        input_layout.addWidget(self.user_input)
        input_layout.addWidget(self.send_button)

        main_layout.addLayout(input_layout)

        # Footer
        footer = QLabel(
            "POWERED BY PYTHON & PYQT5  |  MADE WITH 💜"
        )

        footer.setObjectName("footer")
        footer.setAlignment(Qt.AlignCenter)

        main_layout.addWidget(footer)

        self.setLayout(main_layout)

        # Button connections
        self.send_button.clicked.connect(self.send_message)
        self.user_input.returnPressed.connect(self.send_message)

    # ==================================================
    # 5. MESSAGE DISPLAY SYSTEM
    # ==================================================

    def render_messages(self):

        self.chat_area.clear()

        for message in self.messages:

            safe_message = html.escape(message["text"])
            safe_message = safe_message.replace("\n", "<br>")

            if message["sender"] == "user":

                self.chat_area.append(f"""
                    <div style="
                        background-color: #392B50;
                        color: #F5EDFF;
                        padding: 13px;
                        margin: 9px 0 9px 65px;
                        border-radius: 13px;
                    ">
                        <b style="color: #C9A8FF;">
                            YOU  ◆
                        </b>
                        <br><br>
                        {safe_message}
                    </div>
                """)

            else:

                self.chat_area.append(f"""
                    <div style="
                        background-color: #211C2E;
                        color: #E8DDF8;
                        padding: 13px;
                        margin: 9px 65px 9px 0;
                        border: 1px solid #493761;
                        border-radius: 13px;
                    ">
                        <b style="color: #BFA0F3;">
                            ✦ MINIBOT
                        </b>
                        <br><br>
                        {safe_message}
                    </div>
                """)

        # Typing indicator
        if self.is_typing:

            self.chat_area.append("""
                <div style="
                    background-color: #211C2E;
                    color: #BFA0F3;
                    padding: 12px;
                    margin: 8px 65px 8px 0;
                    border-radius: 13px;
                ">
                    <b>✦ MINIBOT</b>
                    <br><br>
                    <i>Bot is typing...</i> 💜
                </div>
            """)

        # Scroll to latest message
        scrollbar = self.chat_area.verticalScrollBar()
        scrollbar.setValue(scrollbar.maximum())

    # ==================================================
    # 6. ADD USER MESSAGE
    # ==================================================

    def add_user_message(self, message):

        self.messages.append({
            "sender": "user",
            "text": message
        })

        self.render_messages()

    # ==================================================
    # 7. ADD BOT MESSAGE
    # ==================================================

    def add_bot_message(self, message):

        self.messages.append({
            "sender": "bot",
            "text": message
        })

        self.render_messages()

    # ==================================================
    # 8. SEND MESSAGE FUNCTION
    # ==================================================

    def send_message(self):

        if self.is_typing:
            return

        user_message = self.user_input.text().strip()

        if not user_message:
            return

        # Display user message
        self.add_user_message(user_message)

        # Get response
        self.pending_response = get_bot_response(user_message)

        self.is_goodbye = (
            user_message.lower().strip() in ["bye", "goodbye"]
        )

        # Clear input
        self.user_input.clear()

        # Show typing indicator
        self.is_typing = True
        self.send_button.setEnabled(False)
        self.user_input.setEnabled(False)

        self.render_messages()

        # Wait before displaying bot response
        QTimer.singleShot(1200, self.show_bot_response)

    # ==================================================
    # 9. DISPLAY RESPONSE AFTER TYPING
    # ==================================================

    def show_bot_response(self):

        self.is_typing = False

        self.add_bot_message(self.pending_response)

        self.send_button.setEnabled(True)
        self.user_input.setEnabled(True)

        if self.is_goodbye:

            self.user_input.setPlaceholderText(
                "Goodbye! Close the window to exit."
            )

            self.send_button.setEnabled(False)
            self.user_input.setEnabled(False)

        else:
            self.user_input.setFocus()

    # ==================================================
    # 10. CLEAR CHAT FUNCTION
    # ==================================================

    def clear_chat(self):

        self.messages.clear()

        self.is_typing = False
        self.pending_response = ""
        self.is_goodbye = False

        self.send_button.setEnabled(True)
        self.user_input.setEnabled(True)

        self.user_input.clear()
        self.user_input.setPlaceholderText(
            "Type something wonderful..."
        )

        self.add_bot_message(
            "Chat cleared! ✨ "
            "Let's start a fresh conversation! 💜"
        )


# ==================================================
# 11. RUN APPLICATION
# ==================================================

if __name__ == "__main__":

    app = QApplication(sys.argv)

    app.setStyle("Fusion")

    window = DarkChatbot()
    window.show()

    sys.exit(app.exec_())
