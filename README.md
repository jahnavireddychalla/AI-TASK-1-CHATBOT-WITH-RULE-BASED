# AI-TASK-1-CHATBOT-WITH-RULE-BASED
def chatbot(user_input):
    user_input = user_input.lower()

    if "hello" in user_input or "hi" in user_input:
        return "Hello! 👋 How can I help you today?"

    elif "how are you" in user_input:
        return "I'm doing great! Thanks for asking 😊"

    elif "your name" in user_input:
        return "I'm a rule-based chatbot 🤖"

    elif "help" in user_input:
        return "Sure! You can ask me about greetings, my name, or how I feel."

    elif "bye" in user_input or "exit" in user_input:
        return "Goodbye! Have a great day 🌟"

    else:
        return "Sorry, I didn’t understand that. Can you rephrase?"
        

# Chat loop
while True:
    user = input("You: ")
    response = chatbot(user)
    print("Bot:", response)

    if "bye" in user.lower() or "exit" in user.lower():
        break
