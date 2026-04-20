# EliteTech_Task3
!pip install nltk scikit-learn
import nltk

# Download ALL required tokenizer resources safely
nltk.download('punkt')
nltk.download('punkt_tab')   # ✅ Fix for your error
nltk.download('wordnet')
nltk.download('omw-1.4')
knowledge_base = [
    "hello hi hey",
    "how are you doing",
    "what is your name",
    "i am a chatbot created for answering questions",
    "machine learning is a subset of artificial intelligence",
    "artificial intelligence enables machines to think",
    "nlp stands for natural language processing",
    "python is a popular programming language",
    "reportlab is used for generating pdfs",
    "thank you thanks",
    "bye goodbye see you"
]
def preprocess(text):
    text = text.lower()
    tokens = nltk.word_tokenize(text)
    tokens = [lemmatizer.lemmatize(word) for word in tokens if word not in string.punctuation]
    return tokens

def normalize(text):
    return " ".join(preprocess(text))
    vectorizer = TfidfVectorizer(tokenizer=preprocess)

X = vectorizer.fit_transform(knowledge_base)
def chatbot_response(user_input):
    user_input = normalize(user_input)

    user_vec = vectorizer.transform([user_input])
    similarity = cosine_similarity(user_vec, X)

    best_match_idx = similarity.argmax()
    score = similarity[0][best_match_idx]

    if score < 0.2:
        return "I’m not sure I understand. Can you rephrase?"
    else:
        return knowledge_base[best_match_idx]
        print("🤖 Chatbot is ready! Type 'exit' to stop.\n")

while True:
    user_input = input("You: ")

    if user_input.lower() == "exit":
        print("Bot: Goodbye! 👋")
        break

    response = chatbot_response(user_input)
    print("Bot:", response)
