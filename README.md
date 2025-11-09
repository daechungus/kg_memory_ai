# 🧠 Memory AI – Your Personalized Knowledge Graph Assistant

A graph-powered personalized AI assistant that remembers you—not just what you say, but who you are. Built with React, FastAPI, Neo4j, and OpenAI.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---

## 📋 Table of Contents

- [Inspiration](#-inspiration)
- [What it does](#-what-it-does)
- [How we built it](#-how-we-built-it)
- [Setup Instructions](#-setup-instructions)
- [Challenges](#-challenges-we-ran-into)
- [Accomplishments](#-accomplishments-that-were-proud-of)
- [What we learned](#-what-we-learned)
- [What's next](#-whats-next-for-memory-ai)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🚀 Inspiration

We were inspired by a simple but powerful idea: *What if an AI could remember you—not just what you say, but who you are?*  
Traditional AI tools offer impressive responses but forget everything once the session ends. We wanted to build something deeper—an assistant that learns through conversation, remembers over time, and helps users understand themselves better. From that vision, **Memory AI** was born: the first personalized assistant that constructs a dynamic knowledge graph of your interests, skills, and traits.

---

## 💡 What it does

**Memory AI** is a graph-powered personalized assistant that:
- Builds a **dynamic knowledge graph** about you through natural conversation
- Tracks your **interests**, **skills**, **topics of expertise**, and **personality traits**
- Offers **context-aware** and **trait-aware** responses
- Lets you **view, edit, and manage** your knowledge profile
- Learns and evolves with every interaction—like a second brain

Whether you're chatting about hobbies or professional goals, Memory AI listens, understands, and builds your digital memory in real time.

---

## 🔧 How we built it

### 🖥️ Frontend
- **React + TypeScript + Vite** for a modern, performant UI
- **Tailwind CSS + shadcn/ui** for clean, responsive design
- **React Context API** for lightweight state management
- **Axios** for backend communication (REST + WebSocket ready)

### ⚙️ Backend
- **FastAPI** to serve RESTful APIs and manage session memory
- **Neo4j** as the persistent graph database for structured knowledge
- **OpenAI GPT-3.5-turbo** for intelligent, natural language responses
- **NLP pipeline** to extract traits and categorize them into graph nodes
- **In-memory session history** to maintain context during conversations

---

## 🛠️ Setup Instructions

### Prerequisites

- **Node.js** (v18 or higher)
- **Python** (v3.9 or higher)
- **Neo4j Database** (v5.x) - [Download here](https://neo4j.com/download/)
- **OpenAI API Key** - [Get one here](https://platform.openai.com/api-keys)

### Installation

#### 1. Clone the Repository
```bash
git clone https://github.com/daechungus/kg_memory_ai.git
cd kg_memory_ai
```

#### 2. Frontend Setup
```bash
# Install dependencies
npm install

# Start the development server
npm run dev
```
The frontend will be available at `http://localhost:5173`

#### 3. Backend Setup
```bash
# Navigate to backend directory
cd backend

# Create virtual environment
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

#### 4. Configure Environment Variables
```bash
# Copy the example environment file
cp .env.example .env

# Edit .env and add your credentials:
# - OPENAI_API_KEY=your_api_key_here
# - NEO4J_URI=bolt://localhost:7687
# - NEO4J_USER=neo4j
# - NEO4J_PASSWORD=your_password
```

#### 5. Start Neo4j Database
Make sure Neo4j is running on your system. Default connection is `bolt://localhost:7687`.

#### 6. Run the Backend
```bash
# From the backend directory
uvicorn main:app --reload --port 8000
```
The API will be available at `http://localhost:8000`

### Project Structure
```
kg_memory_ai/
├── backend/              # FastAPI backend
│   ├── routes/          # API routes
│   ├── services/        # Business logic
│   ├── memory/          # Session management
│   └── main.py          # Entry point
├── src/                 # React frontend
│   ├── components/      # React components
│   ├── services/        # API integration
│   └── pages/           # Page components
└── public/              # Static assets
```

---

## 🚧 Challenges we ran into

- **Scope vs. personalization**: Keeping memory meaningful while managing complexity
- **Accurate trait extraction** from unstructured conversation using NLP
- **Mapping free-form chat to structured graph data** in Neo4j
- **UI design** that balanced utility, visibility, and clarity

---

## 🏆 Accomplishments that we're proud of

- Built a complete memory loop: from user input → NLP → graph → personalized response
- Live **Neo4j integration** with dynamic trait visualization and updates
- Developed a **visual knowledge dashboard** for managing memory
- Demonstrated **visible personalization**, not just hidden prompt injection

---

## 📚 What we learned

- Graph databases enable flexible and explainable personalization
- Subtle UX signals (e.g., remembering a user’s name) dramatically improve trust
- True personalization needs to be **transparent** and **user-editable**
- Real-time learning is most effective when **users feel in control**

---

## 🚀 What's next for Memory AI

- ✅ Integrate **Faiss** for vector-enhanced memory recall
- ✅ Support **multi-session history** and long-term memory persistence
- ✅ Add **model switcher** for use with local models (Ollama, Claude, Mistral)
- ✅ Enable **voice support** for hands-free interaction
- ✅ Provide **exportable knowledge graphs** for self-reflection or sharing
- ✅ Enhance graph UI with **analytical insights** into your digital self

**Our vision**: every person deserves an AI that truly knows them—not just one that responds to them.

---

## 🤝 Contributing

Contributions are welcome! Please check out our [Contributing Guide](CONTRIBUTING.md) for guidelines on how to contribute.

### Quick Start for Contributors
1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👤 Author

**Daehoon Chung**

- GitHub: [@daechungus](https://github.com/daechungus)

---

## 🙏 Acknowledgments

- Built with [React](https://react.dev/), [FastAPI](https://fastapi.tiangolo.com/), [Neo4j](https://neo4j.com/), and [OpenAI](https://openai.com/)
- UI components from [shadcn/ui](https://ui.shadcn.com/)
- Inspired by the vision of truly personalized AI assistants
