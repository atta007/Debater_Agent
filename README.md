# Debater_Agent

**Debater_Agent** is a debating AI agent that can engage in discussions, make judgments, and provide its final decision.  
This project utilizes the **GROQ API** for LLMs to enable fast and intelligent reasoning.

---

## 🚀 Features
- AI-powered debating capabilities
- Judgment and decision-making
- Powered by **GROQ API** for high-speed LLM responses

---

## 📦 Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/Debater_Agent.git
cd Debater_Agent
```

### 2. Install `uv` (if not installed)
```bash
pip install uv
```
or
```bash
pipx install uv
```

### 3. Install Dependencies
```bash
uv pip install -r requirements.txt
```
If your project uses `pyproject.toml`:
```bash
uv pip install .
```

### 4. Set Environment Variables
Create a `.env` file in the root directory:
```
GROQ_API_KEY=your_api_key_here
```
Or export directly in your terminal:
```bash
export GROQ_API_KEY="your_api_key_here"
```

---

## ▶️ Running the Application

Run the main script:
```bash
uv run python main.py
```

Or, if using the CrewAI CLI:
```bash
uv run crewai run
```

---

## 💡 Example Usage
```bash
uv run python main.py "Debate on renewable energy vs fossil fuels"
```

---

## 🛠 Tech Stack
- **Python**
- **CrewAI**
- **GROQ API**
- **uv** for dependency and execution management

---

## 📜 License
This project is licensed under the MIT License.
