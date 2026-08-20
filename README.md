# Chat-bot-
Chatbot is a Python-based application that communicates with users through text. It accepts user questions or messages and provides predefined responses. It can be used for basic customer support, information sharing, and simple automated assistance.
print("===== Simple Chatbot =====")
print("Type 'bye' to exit.")

while True:
    user = input("You: ").lower()

    if user == "hello" or user == "hi":
        print("Bot: Hello! How can I help you?")

    elif "name" in user:
        print("Bot: My name is Python Chatbot.")

    elif "how are you" in user:
        print("Bot: I am fine. Thank you!")

    elif "help" in user:
        print("Bot: I can answer simple questions.")

    elif user == "bye":
        print("Bot: Goodbye! Have a nice day.")
        break

    else:
        print("Bot: Sorry, I don't understand that.")
