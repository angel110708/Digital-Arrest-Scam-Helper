
print("================================")
print(" DIGITAL ARREST SCAM HELPER")
print("================================")

print("Welcome!")
print("I can help you with digital arrest scam awareness.")
print()
print("You can ask me about:")
print("1. Suspicious calls and messages")
print("2. Financial cyber fraud")
print("3. Cyber crime helpline")


# CHATBOT FUNCTION

def chatbot(question):
    question = question.lower()

    # 1. Arrest-related questions
    if "arrest" in question:
        return (
            "I cannot confirm arrest procedures from my Fact Sheet. "
            "Please verify through official government channels.\n"
            "Fact Sheet Reference: Section 3 - Safety Guidance"
        )

    # 2. Chakshu and suspicious messages
    elif any(word in question for word in [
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

    # 3. Financial cyber fraud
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

    # 4. OTP and password safety
    elif any(word in question for word in [
        "otp", "password", "bank details",
        "banking details", "share my details"
    ]):
        return (
            "Do not share your OTP, password or banking details "
            "with suspicious callers.\n"
            "Fact Sheet Reference: Section 3 - Safety Guidance"
        )

    # 5. Video call safety
    elif any(word in question for word in [
        "video call", "police id", "police identity"
    ]):
        return (
            "A video call does not prove that the caller is real police. "
            "Verify through official channels.\n"
            "Fact Sheet Reference: Section 3 - Safety Guidance"
        )

    # 6. Threats and money demands
    elif any(word in question for word in [
        "pay to close", "transfer money",
        "money under threat", "police case"
    ]):
        return (
            "Do not transfer money under threats. "
            "End the suspicious call and verify through official channels.\n"
            "Fact Sheet Reference: Section 3 - Safety Guidance"
        )

    # 7. Cybercrime portal
    elif any(word in question for word in [
        "cybercrime portal", "report cybercrime",
        "how can i report cybercrime", "cybercrime.gov.in"
    ]):
        return (
            "You can report cybercrime through the National "
            "Cyber Crime Reporting Portal: https://cybercrime.gov.in/\n"
            "Fact Sheet Reference: Section 2 - Cyber Crime Portal"
        )

    # 8. Helpline
    elif "1930" in question or "helpline" in question:
        return (
            "1930 is the helpline for financial cyber fraud.\n"
            "Source: https://cybercrime.gov.in/\n"
            "Fact Sheet Reference: Section 2 - Cyber Crime Portal"
        )

    else:
        return (
            "I don't know. This information is not available "
            "in my Fact Sheet."
        )


# TEST QUESTIONS: 15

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


# UCI DATASET: 10 MESSAGES

uci_messages = [
    "WINNER!! As a valued network customer you have been selected to receivea £900 prize reward!",
    "Had your contract mobile 11 Mnths? Latest Motorola, Sony Ericsson & Nokia phones FREE.",
    "I'm gonna be home soon and i don't want to talk about this stuff anymore tonight, k? I've cried enough today.",
    "SIX chances to win CASH! From 100 to 20,000 pounds txt> CSH11 and send to 87575.",
    "URGENT! You have won a 1 week FREE membership in our £100,000 Prize Jackpot!",
    "What you doing?how are you?",
    "Ok lar... Joking wif u oni...",
    "Cos i was out shopping wif darren jus now",
    "dun say so early hor... U c already then say...",
    "FreeMsg: Txt: CALL to No: 86888 & claim your reward of 3 hours talk time to use from your phone now!"
]


# FICTIONAL INDIAN SCAM MESSAGES: 3

scam_messages = [
    "Your bank account will be blocked. Share your OTP immediately.",
    "A police officer is calling you on video call. Pay money to avoid legal action.",
    "Your Aadhaar will be suspended. Click this unknown link immediately."
]


# COMBINE ALL 28 TESTS

all_tests = []

for question in test_questions:
    all_tests.append(("Question", question))

for message in uci_messages:
    all_tests.append(("UCI Message", message))

for message in scam_messages:
    all_tests.append(("Fictional Scam Message", message))


# RUN TESTS AND SAVE ACTUAL OUTPUTS

print("\n--- CHATBOT TESTING ---")

with open("test_results.txt", "w") as file:

    file.write("DIGITAL ARREST SCAM HELPER\n")
    file.write("TEST EVALUATION RESULTS\n\n")

    for i, test in enumerate(all_tests, 1):

        category, text = test
        answer = chatbot(text)

        print("\nTest", i)
        print("Category:", category)
        print("Input:", text)
        print("Output:", answer)

        file.write("Test " + str(i) + "\n")
        file.write("Category: " + category + "\n")
        file.write("Input: " + text + "\n")
        file.write("Actual Output: " + answer + "\n")
        file.write("Classification: Pending manual review\n")
        file.write("--------------------------------\n")

    file.write("\nTEST SUMMARY\n")
    file.write("Questions: 15\n")
    file.write("UCI Messages: 10\n")
    file.write("Fictional Messages: 3\n")
    file.write("Total Tests: " + str(len(all_tests)) + "\n")
    file.write("Grounded percentage: Not calculated yet\n")

print("\nTotal Tests:", len(all_tests))
print("Test results saved successfully in test_results.txt")


# INTERACTIVE CHATBOT

print("\n--- START CHATBOT ---")
print("Type 'exit' to stop.")

while True:

    user_question = input("\nYou: ")

    if user_question.lower() == "exit":
        print("Chatbot: Stay safe online!")
        break

    answer = chatbot(user_question)
    print("Chatbot:", answer)

