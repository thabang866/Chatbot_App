# Chatbot_App
AI Chatbot that helps businesses answer messages automatically
# legendary_chatbot.py - AI-powered online chatbot

import openai

# Add your OpenAI API key here
openai.api_key = "YOUR_OPENAI_API_KEY"

print("Welcome to Legendary AI Chatbot! Type 'bye' to exit.")

while True:
    user_input = input("You: ")
    if user_input.lower() == "bye":
        print("Chatbot: Goodbye! Stay legendary! 🌟")
        break

    try:
        response = openai.Completion.create(
            engine="text-davinci-003",  # powerful AI engine
            prompt=f"Be an amazing, helpful, funny, wise, and legendary chatbot. Answer clearly and creatively:\n{user_input}",
            max_tokens=300,              # long and detailed responses
            temperature=0.9              # makes answers creative and surprising
        )
        answer = response.choices[0].text.strip()
        print("Chatbot:", answer)

    except Exception as e:
        print("Chatbot: Sorry, something went wrong. Try again!", e)
