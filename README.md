# 🧠 CrewAI YouTube Blog Generator

A multi-agent AI system that researches YouTube content and automatically writes a full blog article based on a topic.

Agents work together:

* **Research Agent** → searches YouTube channel
* **Writer Agent** → writes a high-quality blog
* **YouTube Tool** → fetches video information

---

## 🚀 Features

* Multi-agent collaboration using **CrewAI**
* YouTube content search using **CrewAI Tools**
* Automatic research + blog writing workflow
* Uses **GPT-4-0125-preview** model for high-quality text
* Saves blog output to `new-blog-post.md`
* Fully configurable with `.env`

---

## 📦 Installation

### 1. Clone the project

```bash
git clone <repo-url>
cd project-folder
```

### 2. Install dependencies

```bash
pip install crewai crewai-tools python-dotenv openai
```

(Optional) For secure environments:

```bash
pip install -U crewai[tools]
```

---

## 🔑 Environment Variables

Create a `.env` file:

```
OPENAI_API_KEY=your_openai_api_key_here
```

No other API keys are required.

---

## ▶️ Running the Project

Run the Crew:

```bash
python crew.py
```

This will:

1. Use the Research Agent to fetch YouTube video information
2. Use the Writer Agent to generate a blog article
3. Save the output into **new-blog-post.md**
4. Print the result in terminal

---

## 🧱 Project Structure

```
project/
│── agents.py
│── tasks.py
│── tools.py
│── crew.py
│── .env

```

---

## 🧠 How It Works

### 1. **Research Agent**

* Searches the YouTube channel `@krishnaik06`
* Fetches video details related to `{topic}`

### 2. **Writer Agent**

* Summarizes the research
* Writes a blog article with clean structure

### 3. **Crew**

* Handles agent orchestration
* Maintains memory and caching

---

## 📝 Example Input

```python
result = crew.kickoff(inputs={'topic': 'AI vs ML vs DL vs Data Science'})
```

---

## 📜 Output

* A full multi-paragraph researched blog
* Saved as `new-blog-post.md`

---

