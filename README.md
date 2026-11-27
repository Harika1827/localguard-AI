# 🛡️ LocalGuard AI – Privacy-Aware AI Assistant

**LocalGuard AI** is a privacy-focused AI assistant designed to give users greater control over their personal information when interacting with AI systems.

Unlike traditional AI assistants that may store or retrieve conversation details without sufficient privacy controls, LocalGuard AI introduces a **Contextual Memory Firewall** that evaluates information before it enters the AI memory system.

It intelligently decides whether information should be **Allowed, Denied, or Sent for User Approval** based on its sensitivity, relevance, permissions, and freshness.

## 🚀 Key Features

- **Contextual Memory Firewall:** Evaluates information before storing or retrieving it.
- **Privacy Classification:** Categorizes information into Low, Medium, High, and Do Not Store sensitivity levels.
- **Smart Memory Control:** Allows, denies, or requests user approval before accessing sensitive information.
- **User Consent Management:** Provides control over what personal information can be stored.
- **Memory Expiration:** Supports permission and expiration-based memory management.
- **AI Chat Interface:** Provides an interactive interface to communicate with the AI assistant.
- **RAG-Based Memory Retrieval:** Retrieves relevant stored information using semantic similarity.
- **Privacy Logs:** Maintains records of memory access decisions.
- **Dashboard:** Displays memory information and privacy decisions.

## 🧠 How It Works

1. **User Input:** The user interacts with the AI assistant.
2. **Memory Firewall:** The system evaluates incoming information.
3. **Sensitivity Detection:** Information is classified according to its privacy level.
4. **Decision Engine:** The firewall decides whether to Allow, Deny, or Ask the User.
5. **Memory Management:** Approved information is stored with appropriate permissions.
6. **AI Response:** The assistant generates responses using permitted contextual information.

## 🏗️ System Architecture

User Input → Contextual Memory Firewall → Privacy Classification → Permission Decision → Memory Storage → AI Assistant → Response

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React, JavaScript |
| Backend | Python, FastAPI |
| Database | SQLite |
| AI / LLM | Ollama, Llama 3.2 |
| Embeddings | Nomic Embed Text |
| Retrieval | FAISS / Vector Search |
| API | REST API |

## 📊 Privacy Shield Evaluation

The Privacy Shield was evaluated using 25 hand-labelled test cases across four sensitivity categories.

- Accuracy: **88%**
- Macro F1-score: **0.8743**
- Correct predictions: **22 out of 25**
- Categories tested: Low, Medium, High, Do Not Store

## 🎯 Project Objective

The main objective of LocalGuard AI is to make AI interactions more privacy-aware by introducing a layer of intelligent control between user information and AI memory.

It aims to reduce unnecessary storage and unauthorized use of sensitive personal information while maintaining useful contextual memory.

## 🔮 Future Enhancements

- Full local LLM execution using Ollama.
- Advanced contextual privacy classification.
- Improved semantic memory retrieval.
- Encrypted memory storage.
- Fine-grained user permission management.
- Integration with multiple AI models.

## 👩‍💻 Developed By

**Harika Vanukuri**

AI/ML Developer | VIT-AP University

[GitHub](https://github.com/Harika1827)

---

**Note:** LocalGuard AI is currently a research prototype. Its cloud AI integration and privacy controls demonstrate the proposed architecture; complete offline execution and production-grade privacy guarantees are future enhancements.
