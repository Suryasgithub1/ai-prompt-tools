# 🚀 AI Prompt Generator

A modern web-based tool that transforms simple ideas into highly optimized, detailed prompts for AI language models. Powered by Google Gemini AI.

![AI Prompt Generator](https://img.shields.io/badge/AI-Gemini%201.5%20Flash-blue)
![Python](https://img.shields.io/badge/Python-3.8+-green)
![Flask](https://img.shields.io/badge/Flask-3.0.0-lightgrey)

## ✨ Features

- **Smart Prompt Optimization**: Transforms basic ideas into structured, detailed prompts
- **Customizable Tone**: Choose from 8 different tones (Professional, Witty, Academic, etc.)
- **Multiple Formats**: Support for Blog Posts, Emails, Social Media, Code Snippets, and more
- **Modern UI**: Beautiful, responsive interface with Tailwind CSS
- **Secure API**: Backend handles all API calls to protect your Gemini API key
- **Copy to Clipboard**: One-click copying of generated prompts

## 🛠️ Tech Stack

- **Frontend**: HTML, Vanilla JavaScript, Tailwind CSS
- **Backend**: Python Flask
- **AI Engine**: Google Gemini API (gemini-1.5-flash)

## 📋 Prerequisites

- Python 3.8 or higher
- Google Gemini API key ([Get one here](https://makersuite.google.com/app/apikey))

## 🚀 Quick Start

### 1. Clone or Download the Project

```bash
cd "c:\Users\ACQ146\Desktop\ag\API driven prompt generator"
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure API Key

Create a `.env` file in the project root:

```bash
copy .env.example .env
```

Edit the `.env` file and add your Gemini API key:

```
GEMINI_API_KEY=your_actual_api_key_here
```

### 4. Run the Application

```bash
python app.py
```

The server will start at `http://localhost:5000`

### 5. Open in Browser

Navigate to `http://localhost:5000` in your web browser.

## 📖 Usage

1. **Enter Your Idea**: Type your rough idea or topic in the text area
2. **Select Tone**: Choose the desired tone for your prompt (e.g., Professional, Witty)
3. **Select Format**: Choose the output format (e.g., Blog Post, Email)
4. **Generate**: Click the "Generate Optimized Prompt" button
5. **Copy**: Use the "Copy to Clipboard" button to copy the result

## 🎨 Available Options

### Tones
- Professional
- Witty
- Academic
- Persuasive
- Friendly
- Formal
- Casual
- Inspirational

### Formats
- Blog Post
- Email
- Social Media Caption
- Code Snippet
- Essay
- Tutorial
- Product Description
- Story

## 🔒 Security

- API keys are stored in `.env` file (never committed to version control)
- All API calls are made from the backend
- CORS is configured for local development only

## 📁 Project Structure

```
API driven prompt generator/
├── app.py                  # Flask backend application
├── requirements.txt        # Python dependencies
├── .env.example           # Environment variables template
├── .env                   # Your API key (create this)
├── .gitignore            # Git ignore rules
├── README.md             # This file
└── static/
    ├── index.html        # Main HTML page
    ├── styles.css        # Custom CSS styles
    └── script.js         # Frontend JavaScript
```

## 🐛 Troubleshooting

### API Key Error
If you see "API key not configured", make sure:
- You created a `.env` file in the project root
- The file contains `GEMINI_API_KEY=your_key_here`
- You restarted the Flask server after creating the file

### Module Not Found Error
Run `pip install -r requirements.txt` to install all dependencies.

### Port Already in Use
If port 5000 is already in use, edit `app.py` and change the port number:
```python
app.run(debug=True, host='0.0.0.0', port=5001)
```

## 🎯 Example

**Input:**
- Topic: "Write a blog post about coffee"
- Tone: Professional
- Format: Blog Post

**Output:**
A detailed, structured prompt that includes context, persona, constraints, and specific instructions for generating a high-quality blog post about coffee.

## 📝 License

This project is open source and available for personal and commercial use.

## 🤝 Contributing

Feel free to fork this project and customize it for your needs!

## 💡 Tips

- Be specific with your input topic for better results
- Experiment with different tone and format combinations
- The more context you provide, the better the optimized prompt will be

---

Built with ❤️ using Google Gemini AI
# ai-prompt-tools
