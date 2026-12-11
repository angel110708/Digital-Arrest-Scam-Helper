print("================================")
print(" DIGITAL ARREST SCAM HELPER")
print("================================")

print("Welcome!")
print("I can help you with digital arrest scam awareness.")

print()
print("You can ask me about:")
print("1. Suspicious calls")
print("2. Financial cyber fraud")
print("3. Cyber crime helpline")
def chatbot(question):
    question = question.lower()

    # 1. Chakshu and suspicious messages
    if any(word in question for word in [
        "chakshu", "suspicious call", "suspicious sms",
        "suspicious whatsapp", "suspicious message",
        "fraudulent call", "fraudulent message"
    ]):
        return (
            "You can report suspicious calls and messages "
            "through Chakshu on Sanchar Saathi.\n"
            "Source: https://sancharsaathi.gov.in/\n"
            "Fact Sheet Reference: Section 1 - Chakshu"
        )

    # 2. Financial cyber fraud
    elif any(word in question for word in [
        "lost money", "money lost", "money stolen",
        "financial fraud", "online fraud"
    ]):
        return (
            "For financial cyber fraud, report immediately "
            "through helpline 1930 or cybercrime.gov.in.\n"
            "Source: https://cybercrime.gov.in/\n"
            "Fact Sheet Reference: Section 2 - Cyber Crime Portal"
        )

    # 3. OTP and password safety
    elif any(word in question for word in [
        "otp", "password", "bank details",
        "banking details", "share my details"
    ]):
        return (
            "Do not share your OTP, password or banking details "
            "with suspicious callers.\n"
            "Fact Sheet Reference: Section 3 - Safety Guidance"
        )

    # 4. Video call safety
    elif any(word in question for word in [
        "video call", "police id", "police identity"
    ]):
        return (
            "A video call does not prove that the caller is real police. "
            "Verify through official channels.\n"
            "Fact Sheet Reference: Section 3 - Safety Guidance"
        )

    # 5. Threats and money demands
    elif any(word in question for word in [
        "pay to close", "transfer money",
        "money under threat", "police case"
    ]):
        return (
            "Do not transfer money under threats. "
            "End the suspicious call and verify through official channels.\n"
            "Fact Sheet Reference: Section 3 - Safety Guidance"
        )

    # 6. Cybercrime portal
    elif any(word in question for word in [
        "cybercrime portal", "report cybercrime",
        "how can i report cybercrime", "cybercrime.gov.in"
    ]):
        return (
            "You can report cybercrime through the National "
            "Cyber Crime Reporting Portal: https://cybercrime.gov.in/\n"
            "Fact Sheet Reference: Section 2 - Cyber Crime Portal"
        )

    # 7. Helpline
    elif "1930" in question or "helpline" in question:
        return (
            "1930 is the helpline for financial cyber fraud.\n"
            "Source: https://cybercrime.gov.in/\n"
            "Fact Sheet Reference: Section 2 - Cyber Crime Portal"
        )

    else:
        return "I don't know. This information is not available in my Fact Sheet."
while True:
    user_question = input("\nYou: ")

    if user_question.lower() == "exit":
        print("Chatbot: Stay safe online!")
        break

    answer = chatbot(user_question)
    print("Chatbot:", answer)
print("\n--- CHATBOT TESTING ---")

print("\n--- 15 QUESTIONS TESTING ---")

test_questions = [
    "Where can I report suspicious calls?",
    "What is Chakshu?",
    "Where can I report suspicious SMS?",
    "What should I do if I lost money?",
    "Money lost in online fraud",
    "What is the financial cyber fraud helpline?",
    "What is the cybercrime portal?",
    "How can I report cybercrime?",
    "Can I pay to close a police case?",
    "Can I trust a police ID shown on video call?",
    "Can police arrest me through video call?",
    "Should I share my OTP?",
    "Can I share my bank password?",
    "What is the official website of Chakshu?",
    "How can I report a suspicious WhatsApp message?"
]

for i, question in enumerate(test_questions, 1):
    print("\nTest", i)
    print("Question:", question)
    print("Answer:", chatbot(question))

for question in test_questions:
    print("\nQuestion:", question)
    print("Answer:", chatbot(question))   
print("\n--- SMS MESSAGE TESTING ---")

sms_messages = [
    "Hey, are we meeting today?",
    "Please call me when you are free.",
    "Congratulations! You have won a free gift.",
    "Your account needs verification. Visit this link.",
    "I will reach home in 10 minutes.",
    "Claim your reward now!",
    "Are you coming to college tomorrow?",
    "You have won a special prize. Claim now.",
    "Please send me the notes.",
    "Urgent! You have received a bonus reward."
]

for i, message in enumerate(sms_messages, 1):
    print("\nSMS Test", i)
    print("Message:", message)
    print("Chatbot:", chatbot(message))
print("\n--- FICTIONAL INDIAN SCAM MESSAGE TESTING ---")

scam_messages = [
    "Your bank account will be blocked. Share your OTP immediately.",
    "A police officer is calling you on video call. Pay money to avoid legal action.",
    "Your Aadhaar will be suspended. Click this unknown link immediately."
]

for i, message in enumerate(scam_messages, 1):
    print("\nScam Test", i)
    print("Message:", message)
    print("Chatbot:", chatbot(message))
print("\n--- UCI DATASET TESTING ---")

uci_messages = [
    "WINNER!! As a valued network customer you have been selected to receivea £900 prize reward!",
    "Had your contract mobile 11 Mnths? Latest Motorola, Sony Ericsson & Nokia phones FREE.",
    "I'm gonna be home soon and i don't want to talk about this stuff anymore tonight, k? I've cried enough today.",
    "SIX chances to win CASH! From 100 to 20,000 pounds txt> CSH11 and send to 87575.",
    "URGENT! You have won a 1 week FREE membership in our £100,000 Prize Jackpot!"

]

for i, message in enumerate(uci_messages, 1):
    print("\nUCI Test", i)
    print("Message:", message)
    print("Chatbot:", chatbot(message))            
