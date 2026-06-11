# J.A.R.V.I.S AI Desktop Assistant

A powerful AI-powered desktop assistant inspired by Tony Stark's J.A.R.V.I.S, built using Python, Google Gemini AI, PyQt6, Playwright, OpenCV, and system automation tools.

The assistant can understand natural language commands, control your computer, manage files, perform web searches, automate browsers, generate code, and interact with applications through a futuristic desktop interface.

---

## Features

### AI-Powered Conversations

* Google Gemini integration
* Natural language understanding
* Context-aware responses
* Memory management system

### Desktop Automation

* Open and control applications
* Control system settings
* Manage windows and processes
* Keyboard and mouse automation

### Browser Automation

* Open websites automatically
* Control browser actions
* Search the web
* Navigate webpages

### File Management

* Create, move, copy, rename, and delete files
* Process PDFs, documents, spreadsheets, and images
* Analyze and summarize files
* Extract information from documents

### AI Development Tools

* Generate source code
* Debug applications
* Review code
* Create complete projects automatically

### Computer Vision

* Screen analysis
* Screenshot processing
* Image understanding using Gemini Vision
* OCR and image-based assistance

### Productivity Features

* Weather reports
* Reminders and scheduling
* Message sending automation
* Flight search assistance

### Gaming Utilities

* Game detection
* Steam integration
* Game update management

---

## Tech Stack

### Programming Language

* Python

### AI Models

* Google Gemini 2.5 Flash
* Gemini Native Audio

### GUI

* PyQt6

### Browser Automation

* Playwright

### Computer Vision

* OpenCV
* MSS
* Pillow

### System Automation

* PyAutoGUI
* PyGetWindow
* PyWinAuto

### Data Processing

* Pandas
* NumPy

### Search & Scraping

* DuckDuckGo Search
* BeautifulSoup4
* Requests

---

## Project Structure

```text
JARVIS/
│
├── actions/
│   ├── browser_control.py
│   ├── weather_report.py
│   ├── web_search.py
│   ├── youtube_video.py
│   └── ...
│
├── agent/
│   ├── planner.py
│   ├── executor.py
│   ├── task_queue.py
│   └── error_handler.py
│
├── memory/
│   ├── memory_manager.py
│   └── long_term.json
│
├── core/
│   └── prompt.txt
│
├── main.py
├── setup.py
├── requirements.txt
└── README.md
```

---

## Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/jarvis-ai-assistant.git

cd jarvis-ai-assistant
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Install Playwright Browsers

```bash
playwright install
```

Or simply run:

```bash
python setup.py
```

---

## Configuration

Create:

```text
config/api_keys.json
```

Example:

```json
{
  "gemini_api_key": "YOUR_GEMINI_API_KEY",
  "os_system": "windows"
}
```

---

## Running the Assistant

```bash
python main.py
```

The futuristic PyQt6 interface will launch and J.A.R.V.I.S will be ready to accept commands.

---

## Example Commands

```text
Open Chrome

Search the web for AI trends

Show weather in Delhi

Set a reminder tomorrow at 9 PM

Open WhatsApp

Analyze this file

Generate Python code for a calculator

Take a screenshot

Increase system volume

Find flights from Delhi to Mumbai
```

---

## Requirements

* Python 3.10+
* Google Gemini API Key
* Windows 10/11 (Recommended)
* Internet Connection

---

## Future Improvements

* Local LLM support
* Voice cloning
* Smart home integration
* Mobile companion app
* Multi-agent workflows
* Advanced memory system

---

## Author

Jatin Kumar Singh

B.Tech Computer Science Engineering
IILM University, Greater Noida

GitHub: https://github.com/jatinkumar2185

LinkedIn: https://linkedin.com/in/jatin-kumar-singh-97869a355

---

## License

This project is developed for educational and research purposes.

```
```
