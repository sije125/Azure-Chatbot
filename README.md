# Azure AI Chatbot

A Flask-based web application that integrates with Azure OpenAI to provide an interactive chat interface.

## Features

- **Interactive Chat Interface**: Clean and intuitive chat UI for conversations with AI
- **Light/Dark Mode Toggle**: Switch between light and dark themes with a single click. Your preference is automatically saved and persists across sessions
- **Conversation History**: Maintains context throughout the conversation for more coherent responses
- **Reset Functionality**: Clear conversation history and start fresh anytime
- **Azure OpenAI Integration**: Powered by Azure's OpenAI service for reliable AI responses

## Light/Dark Mode

The chatbot includes a theme toggle button in the header:
- Click the **🌙 Dark Mode** button to switch to dark theme
- Click the **☀️ Light Mode** button to switch back to light theme
- Your theme preference is automatically saved to browser localStorage and will be remembered on future visits

## Prerequisites

- Python 3.7+
- Azure OpenAI account with API access
- Azure OpenAI endpoint and API key

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd Azure-Chatbot
```

2. Install dependencies:
```bash
pip install flask openai python-dotenv
```

3. Create a `.env` file in the root directory with your Azure credentials:
```env
AZURE_OPENAI_KEY=your_api_key_here
AZURE_OPENAI_ENDPOINT=your_endpoint_here
DEPLOYMENT_NAME=your_deployment_name_here
```

## Usage

1. Start the Flask application:
```bash
python app.py
```

2. Open your browser and navigate to:
```
http://localhost:5000
```

3. Start chatting with the AI assistant!

## Project Structure

```
Azure-Chatbot/
├── app.py              # Flask application and API routes
├── templates/
│   └── index.html      # Main chat interface
├── static/
│   └── style.css       # Styles (including dark mode)
├── .env                # Environment variables (not tracked)
└── README.md           # This file
```

## Technologies Used

- **Flask**: Python web framework
- **Azure OpenAI**: AI model service
- **HTML/CSS/JavaScript**: Frontend interface
- **localStorage**: Theme preference persistence

## Configuration

The chatbot can be configured by modifying the following parameters in `app.py`:

- `max_tokens`: Maximum length of AI responses (default: 800)
- `temperature`: Controls randomness of responses (default: 0.7)
- System prompt: Modify the initial system message to change AI behavior

## License

This project is open source and available under the MIT License. 
