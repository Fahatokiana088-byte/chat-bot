print("Bot : Salut ! Écris 'quitter' pour terminer.")

while True:
    message = input("Toi : ").strip().lower()

    if message in ("quitter", "exit", "bye"):
        print("Bot : À bientôt !")
        break
    elif "bonjour" in message or "salut" in message:
        print("Bot : Bonjour ! Comment ça va ?")
    elif "ça va" in message or "comment vas-tu" in message:
        print("Bot : Ça va bien, merci !")
    else:
        print("Bot : Je ne sais pas encore répondre à ça.")
