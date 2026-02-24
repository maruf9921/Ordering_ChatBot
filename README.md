<div align="center">

# 🍽️ Ordering ChatBot

### An AI-powered conversational food ordering agent built with LangChain, LangGraph & OpenAI

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![LangChain](https://img.shields.io/badge/LangChain-0.3%2B-green?style=for-the-badge)](https://www.langchain.com/)
[![LangGraph](https://img.shields.io/badge/LangGraph-ReAct%20Agent-orange?style=for-the-badge)](https://www.langchain.com/langgraph)
[![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4o--mini-412991?style=for-the-badge&logo=openai&logoColor=white)](https://openai.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

<p>
  A fully autonomous food ordering assistant that understands natural language, manages your cart intelligently, collects delivery details, and persists orders — all powered by a LangGraph ReAct agent.
</p>

</div>

---

## 📖 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Architecture](#-architecture)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Usage](#-usage)
- [Agent Tools](#-agent-tools)
- [Security](#-security)
- [Contributing](#-contributing)
- [License](#-license)
- [Author](#-author)

---

## 🌟 Overview

**Ordering ChatBot** is an intelligent, multi-turn conversational agent designed to simulate a real restaurant ordering experience. Built on top of the **LangGraph ReAct (Reason + Act)** framework, the agent autonomously decides which tools to call based on the customer's input — without hardcoded flows or brittle rule engines.

Customers can browse the menu, add or review items, and confirm their delivery details entirely through natural language. All orders are persisted to an Excel file for easy record-keeping.

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 🗂️ **Dynamic Menu Retrieval** | Reads the live food menu from `menu.xlsx` and presents it on demand |
| 🛒 **Cart Management** | Adds validated items with quantities; auto-calculates subtotals |
| 🧾 **Itemized Order Summary** | Displays a full breakdown with quantities, unit prices, and grand total |
| 💾 **Order Persistence** | Saves confirmed orders with customer details to `orders.xlsx` |
| 🤖 **ReAct Agent Architecture** | Autonomous tool-calling decisions via LangGraph's `create_react_agent` |
| 💬 **Full Conversation History** | Maintains message context across the entire session for coherent multi-turn dialogue |
| 🔒 **Input Validation** | Validates all items against the menu before adding to cart |

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────┐
│                    User Interface                    │
│              (Terminal / Jupyter Input)              │
└──────────────────────────┬──────────────────────────┘
                           │ HumanMessage
                           ▼
┌─────────────────────────────────────────────────────┐
│           LangGraph ReAct Agent Loop                 │
│                                                     │
│   ┌──────────────────────────────────────────┐      │
│   │    ChatOpenAI  (GPT-4o-mini, T=0.7)      │      │
│   │    Reasons → Selects Tool → Observes     │      │
│   └──────────────────────────────────────────┘      │
│                                                     │
│   ┌──────────┐ ┌──────────────┐ ┌───────────────┐  │
│   │get_menu()│ │add_to_order()│ │get_order_total│  │
│   │          │ │              │ │  ()           │  │
│   └────┬─────┘ └──────┬───────┘ └──────┬────────┘  │
│        │              │                │            │
│   ┌────┴──────────────┴────────────────┴────────┐   │
│   │              save_order()                   │   │
│   └─────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────┘
                           │
              ┌────────────┴────────────┐
              │                         │
         menu.xlsx                 orders.xlsx
     (Read — Menu Data)      (Read/Write — Order Records)
```

---

## 🛠️ Tech Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Language Model** | OpenAI GPT-4o-mini | Natural language understanding & reasoning |
| **Agent Framework** | LangGraph `create_react_agent` | Autonomous tool-calling loop |
| **LLM Client** | LangChain OpenAI | Model invocation & message formatting |
| **Data Layer** | Pandas + openpyxl | Excel-based menu & order storage |
| **Language** | Python 3.10+ | Core runtime |

---

## 📁 Project Structure

```
Ordering_ChatBot/
│
├── 📓 OrderingAgent.ipynb    # Main agent — all tools, agent setup, and chat loop
├── 📊 menu.xlsx              # Food menu (Food Name, Price columns required)
├── 📊 orders.xlsx            # Auto-generated file storing placed orders
├── 🔑 constant.py            # OpenAI API key (excluded from version control)
├── 📋 requirements.txt       # Python package dependencies
└── 📄 README.md
```

---

## 🚀 Getting Started

### Prerequisites

- Python 3.10 or higher
- An [OpenAI API Key](https://platform.openai.com/api-keys)

---

### 1. Clone the Repository

```bash
git clone https://github.com/maruf9921/Ordering_ChatBot.git
cd Ordering_ChatBot
```

### 2. Create & Activate a Virtual Environment

```bash
# Create
python -m venv .venv

# Activate — macOS/Linux
source .venv/bin/activate

# Activate — Windows
.venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Your API Key

Create a `constant.py` file in the project root:

```python
# constant.py
openai_key = "sk-your-openai-api-key-here"
```

> ⚠️ **Important:** Add `constant.py` to your `.gitignore` immediately. Never commit API keys to version control.

### 5. Prepare `menu.xlsx`

Create a file named `menu.xlsx` in the project root with the following structure:

| Food Name       | Price (BDT) |
|-----------------|-------------|
| Chicken Burger  | 150         |
| Beef Pizza      | 280         |
| French Fries    | 80          |
| Mango Juice     | 60          |

> The column headers must match exactly: `Food Name` and `Price (BDT)`.

---

## 💬 Usage

Launch the notebook in Jupyter:

```bash
jupyter notebook OrderingAgent.ipynb
```

Run all cells — the `chat()` function starts an interactive terminal session.

---

### Example Conversation

```
🍽️ Welcome to the Food Ordering Chatbot!
You can ask about the menu or place an order.
Type 'exit' to end the chat.

You: Hi, what's on the menu?

Bot: Welcome! Here's our menu:
     Food Name         Price (BDT)
     Chicken Burger    150
     Beef Pizza        280
     French Fries       80
     Mango Juice        60

You: I'd like 2 Chicken Burgers and 1 Mango Juice.

Bot: ✅ Added 2 x Chicken Burger — Subtotal: 300 BDT
     ✅ Added 1 x Mango Juice    — Subtotal: 60 BDT

You: Show me my order.

Bot: 📋 Your Order Summary:
     1. Chicken Burger  | Qty: 2 | Unit: 150 BDT | Total: 300 BDT
     2. Mango Juice     | Qty: 1 | Unit: 60 BDT  | Total: 60 BDT

     Grand Total: 360 BDT

You: Place the order.

Bot: Great choice! To confirm your order, I'll need a few details.
     What's your full name?

You: Abdullah Al Maruf

Bot: What's your delivery address?

You: 123 Mirpur, Dhaka

Bot: And your phone number?

You: 01700000000

Bot: ✅ Order Placed Successfully!
     Customer: Abdullah Al Maruf | Phone: 01700000000
     Address: 123 Mirpur, Dhaka
     Total: 360 BDT
     Thank you for ordering! 🙏
```

---

## 🔧 Agent Tools

| Tool | Signature | Description |
|------|-----------|-------------|
| `get_menu` | `get_menu()` | Reads `menu.xlsx` and returns the full formatted menu |
| `add_to_order` | `add_to_order(item_name: str, quantity: int)` | Validates item against the menu and appends it to the active cart |
| `get_order_total` | `get_order_total()` | Returns an itemized order breakdown with grand total in BDT |
| `save_order` | `save_order(full_name: str, address: str, phone_number: str)` | Persists the order to `orders.xlsx` and resets the cart |

---

## 🔒 Security

- **API Key**: Store your OpenAI key in `constant.py` and always add it to `.gitignore`
- **Customer Data**: `orders.xlsx` contains personally identifiable information (PII). Do not commit it to a public repository
- **Recommended `.gitignore` entries:**

```gitignore
constant.py
orders.xlsx
.venv/
__pycache__/
*.pyc
```

---

## 🤝 Contributing

Contributions are welcome and appreciated! Here's how to get started:

1. **Fork** the repository
2. **Create** your feature branch
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. **Commit** your changes with a clear message
   ```bash
   git commit -m "feat: add your feature description"
   ```
4. **Push** to your branch
   ```bash
   git push origin feature/your-feature-name
   ```
5. **Open a Pull Request** against the `main` branch

Please follow [Conventional Commits](https://www.conventionalcommits.org/) for commit messages.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## 👤 Author

<div align="center">

**Abdullah Al Maruf**

[![GitHub](https://img.shields.io/badge/GitHub-maruf9921-181717?style=for-the-badge&logo=github)](https://github.com/maruf9921)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://linkedin.com/in/your-profile)

*If you found this project helpful, please consider giving it a ⭐ on GitHub!*

</div>
