# LifeOS AI – AI-Powered Personal Task Management Assistant

LifeOS AI is an AI-powered personal productivity assistant designed to help users manage their tasks and personal profiles through natural-language conversations on Telegram.

Built using **n8n, Google Gemini, Telegram Bot API and Google Sheets**, the system combines AI-powered conversations with workflow automation and cloud-based data storage.

The project aims to simplify everyday task management by allowing users to create, view, update and delete tasks simply by chatting with an AI assistant.

## 🚀 Features

### 1. AI-Powered Assistant
- Understands natural-language messages.
- Provides conversational responses.
- Helps users manage their daily tasks.
- Uses Google Gemini for AI-powered interactions.

### 2. User Management
- Automatic user registration.
- Returning user recognition.
- View user profile information.
- Update user profile information.
- Identify users through their Telegram ID.
- Maintain separate user records.

### 3. Task Management
- Create new tasks.
- View existing tasks.
- Retrieve task information.
- Update task details.
- Change task priorities.
- Update task statuses.
- Modify due dates.
- Delete tasks.

### 4. Multi-User Support
- Supports multiple Telegram users.
- Identifies users using their Telegram IDs.
- Associates tasks with the corresponding user.
- Stores user and task information in Google Sheets.

### 5. Automated Workflow
- Processes incoming Telegram messages.
- Uses an AI Agent to understand user requests.
- Executes the appropriate Google Sheets operations.
- Sends AI-generated responses through Telegram.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and AI Agent orchestration |
| Google Gemini | Natural-language understanding and AI responses |
| Telegram Bot API | User interaction and messaging |
| Google Sheets | User and task data storage |
| Simple Memory | Conversation context management |

## 🏗️ System Architecture

The project follows an automation-based architecture built entirely in n8n.

**Workflow:**

1. Telegram Trigger receives a message.
2. The message is passed to the AI Agent.
3. Google Gemini processes the user's request.
4. Simple Memory maintains conversational context.
5. The AI Agent uses connected Google Sheets tools when data operations are required.
6. Google Sheets retrieves or modifies the corresponding records.
7. The Telegram Send Message node returns the response to the user.

## 📊 Database Structure

The project uses a Google Spreadsheet named **LifeOS AI Database**.

### Users Sheet

| Column | Description |
|---|---|
| User_ID | Unique user identifier |
| User_Name | Registered user name |
| Telegram_Chat_ID | Telegram chat identifier |
| Email | User email, if provided |
| Created_At | Registration timestamp |

### Tasks Sheet

| Column | Description |
|---|---|
| Task_ID | Unique task identifier |
| User_ID | Associated user identifier |
| Task_Name | Task title |
| Description | Task details |
| Priority | High, Medium or Low |
| Due_Date | Task deadline |
| Status | Task status |
| Created_At | Task creation timestamp |

## ⚙️ Project Setup

### Prerequisites

- An n8n account.
- A Telegram account.
- A Telegram bot created through BotFather.
- A Google account.
- A Google Gemini API key.

### Setup Instructions

1. Create a Telegram bot using BotFather.
2. Configure Telegram credentials in n8n.
3. Create a Google Gemini API key through Google AI Studio.
4. Configure the Gemini credentials in n8n.
5. Create a Google Spreadsheet named `LifeOS AI Database`.
6. Create the `Users` and `Tasks` sheets with the required column headings.
7. Connect your Google account to n8n using Google Sheets credentials.
8. Import the LifeOS AI workflow JSON into n8n.
9. Configure the required credentials for the imported nodes.
10. Verify the Telegram Trigger, AI Agent, Simple Memory, Google Sheets tools and Send Message node.
11. Publish the workflow and test the Telegram bot.

**Note:** The exported workflow may require credential selection and configuration before it can run in another n8n account.

## 🔐 Security Notes

- API keys and bot tokens must be stored securely in n8n credentials.
- Never upload private credentials to GitHub.
- Do not upload private Google Sheets records.
- Review exported workflow JSON files before publishing.
- Configure access permissions carefully for the Google Spreadsheet.

## 📸 Screenshots

Project screenshots are available in the `screenshots` folder.

They demonstrate:
- Complete n8n workflow.
- Telegram chatbot interaction.
- User management.
- Task management.
- Google Sheets database structure.

## 🔮 Future Improvements

Potential future enhancements include:

- Web-based chat interface.
- Daily AI planning.
- Task analytics and productivity reports.
- Automated deadline reminders.
- Additional productivity features.

These are planned enhancements and are not part of the currently completed implementation.

## 🎯 Project Objective

The primary objective of LifeOS AI is to demonstrate how AI agents and workflow automation can simplify personal productivity and task management.

By combining natural-language interaction, automated workflows and cloud-based data storage, LifeOS AI provides a conversational approach to managing everyday tasks.

## 👨‍💻 Author

**Akash R.**

Developed as an AI-powered workflow automation project.

---

⭐ If you find this project interesting, consider giving the repository a star!
