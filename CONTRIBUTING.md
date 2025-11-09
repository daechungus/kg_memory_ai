# Contributing to Memory AI

Thank you for your interest in contributing to Memory AI! This document provides guidelines and instructions for contributing.

### Prerequisites

- Node.js (v18 or higher)
- Python (v3.9 or higher)
- Neo4j Database (v5.x)
- OpenAI API Key

### Setup Instructions

1. **Clone the repository**
```bash
git clone https://github.com/daechungus/kg_memory_ai.git
cd kg_memory_ai
```

2. **Frontend Setup**
```bash
npm install
npm run dev
```

3. **Backend Setup**
```bash
cd backend
python -m venv venv

# On Windows
venv\Scripts\activate
# On macOS/Linux
source venv/bin/activate

pip install -r requirements.txt
```

4. **Environment Configuration**
```bash
# Copy the example env file
cp .env.example backend/.env

# Edit backend/.env and add your credentials:
# - OPENAI_API_KEY
# - NEO4J_URI, NEO4J_USER, NEO4J_PASSWORD
```

5. **Start Neo4j Database**
```bash
# Follow Neo4j installation guide for your OS
# https://neo4j.com/docs/operations-manual/current/installation/
```

6. **Run the Backend**
```bash
cd backend
uvicorn main:app --reload --port 8000
```

## 🔧 Development Workflow

1. **Create a new branch** for your feature or bugfix
```bash
git checkout -b feature/your-feature-name
```

2. **Make your changes** and test thoroughly

3. **Commit your changes** with clear, descriptive messages
```bash
git add .
git commit -m "Add: Description of your changes"
```

4. **Push to your fork**
```bash
git push origin feature/your-feature-name
```

5. **Create a Pull Request** with a clear description of changes

## 📝 Code Style Guidelines

### TypeScript/React
- Use functional components with hooks
- Follow ESLint configuration
- Use TypeScript types (avoid `any`)
- Keep components small and focused

### Python
- Follow PEP 8 style guide
- Use type hints
- Add docstrings to functions and classes
- Keep functions focused and testable

## 🧪 Testing

Before submitting a PR, ensure:
- [ ] Code follows style guidelines
- [ ] All existing tests pass
- [ ] New features include tests
- [ ] No linting errors

## 🐛 Reporting Bugs

When reporting bugs, please include:
- Clear description of the issue
- Steps to reproduce
- Expected vs actual behavior
- Environment details (OS, browser, versions)
- Screenshots if applicable

## 💡 Feature Requests

We welcome feature requests! Please:
- Check existing issues first
- Provide clear use case
- Explain expected behavior
- Consider implementation approach

## 📜 License

By contributing, you agree that your contributions will be licensed under the MIT License.

## ❓ Questions?

Feel free to open an issue for any questions or clarifications!

