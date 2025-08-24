# 🧠 Inventory AI Chat Agent (n8n)

This project is an AI-powered inventory assistant built using **n8n**.  
It enables users to interact with inventory stored in a Google Sheet via natural language, using OpenAI's language model.  

The bot can:
- 📄 Read items from a Google Sheet (used like a CSV)
-✏️ Update quantities and product info
- ❌ Delete discontinued items
- 🤖 All through a chat interface powered by AI

---

## 🔧 How It Works

The agent is built using n8n’s visual automation nodes and:
- 🧠 **LangChain Agent** to understand user queries
- 🔌 **OpenAI API** to interpret messages
- 📄 **Google Sheets nodes** to read, update, and delete inventory data
- 💬 **ChatTrigger** to receive user messages and respond

---

## 🛠️ Tech Stack

| Component      | Purpose                          |
|----------------|----------------------------------|
| `n8n`          | Automation platform              |
| `OpenAI GPT-4o`| Natural language understanding   |
| `Google Sheets`| Inventory data storage           |
| `LangChain`    | Agent-based reasoning            |

---

## 📁 Repository Structure

```bash
.
├── inventory-ai-workflow.json   # n8n workflow file (import into your n8n instance)
└── README.md
🚀 Getting Started
1. Clone the repo or download the JSON
bash
Copy
Edit
git clone https://github.com/yourusername/inventory-ai-chat-agent-n8n.git
Or download the inventory-ai-workflow.json manually.

2. Import into n8n
Open your n8n instance (local/cloud)

Click "Import Workflow"

Upload inventory-ai-workflow.json

3. Setup Credentials
⚠️ This public workflow does not include private API keys or credentials.
You’ll need to connect your own:

Google Sheets OAuth2

OpenAI API Key

4. Replace Google Sheet
The current demo workflow is connected to a public sheet (read/write enabled).

You can either:

Use this demo sheet to test

Or create your own copy and replace the documentId and sheetName in the relevant nodes

📊 Example Sheet Structure
Item Name	Quantity	Item ID
Milk	20	001
Eggs	100	002
Bread	50	003

💬 Example Prompts
Try saying things like:

"Show me all items with quantity less than 10"

"Update quantity of Bread to 30"

"Delete item Milk from inventory"

🧠 Memory and Reasoning
The bot uses memory buffers to remember context and multiple tools (Google Sheets functions) to act upon your intent — so you can have back-and-forth conversations without repeating commands.

📜 License
MIT License
Feel free to fork, use, and improve!

🤝 Contributions Welcome
If you'd like to extend the agent, improve prompt engineering, or add support for other tools like Airtable, feel free to open a PR!

📫 Contact
Built by Okasha Shehbaz Mueed
📧 okashamueed.engr@gmail.com
🔗 https://www.linkedin.com/in/okashashehbazmueed-engr/