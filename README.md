# AI Web Scraper

A powerful AI-driven web scraping application that combines web automation, HTML parsing, and large language models to intelligently extract and process information from websites.

## Features

- **Automated Web Scraping**: Uses Selenium with Scraping Browser for reliable website access and captcha handling
- **Smart Content Extraction**: Extracts and cleans HTML body content, removing scripts and styles
- **AI-Powered Parsing**: Leverages Ollama with Llama3 LLM to intelligently parse and extract specific information based on natural language descriptions
- **Interactive UI**: Built with Streamlit for an intuitive user interface
- **Chunked Processing**: Handles large web pages by splitting content into manageable chunks for processing

## Project Structure

```
AIWebScraper/
├── main.py              # Streamlit UI application
├── scrape.py            # Web scraping functions using Selenium
├── parse.py             # AI-powered content parsing with Ollama
├── requirements.txt     # Project dependencies
└── README.md            # This file
```

## How It Works

### 1. Web Scraping (`scrape.py`)
- Connects to Scraping Browser using Selenium
- Automatically handles CAPTCHAs
- Extracts the full page HTML
- Cleans the HTML by removing scripts and unnecessary styling
- Returns clean, text-based content

### 2. AI Parsing (`parse.py`)
- Takes cleaned content and splits it into manageable chunks
- Uses Ollama with Llama3 model to process each chunk
- Extracts specific information based on natural language descriptions
- Combines results from all chunks into a single response

### 3. User Interface (`main.py`)
- Streamlit-based web application
- Input field for website URLs
- Button to trigger scraping
- Text area to display extracted DOM content
- Input for parsing descriptions
- Display of parsed results

## Installation

### Prerequisites
- Python 3.8+
- Ollama installed with Llama3 model loaded
- Scraping Browser API credentials

### Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd AIWebScraper
   ```

2. **Create and activate virtual environment**
   ```bash
   python -m venv ai
   source ai/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up environment variables**
   Create a `.env` file in the project root:
   ```
   SBR_WEBDRIVER=<your-scraping-browser-url>
   ```

## Dependencies

- **streamlit**: Web application framework
- **langchain**: LLM orchestration
- **langchain_ollama**: Ollama integration for LangChain
- **selenium**: Web browser automation
- **beautifulsoup4**: HTML parsing and cleaning
- **lxml**: XML/HTML processing
- **html5lib**: HTML parsing
- **python-dotenv**: Environment variable management

## Usage

### Running the Application

```bash
streamlit run main.py
```

The application will start at `http://localhost:8501`

### Workflow

1. **Enter a website URL** in the text input field
2. **Click "Scrape Website"** to extract the page content
3. **View the DOM Content** in the expandable section
4. **Describe what to extract** (e.g., "Extract all product names and prices")
5. **Click "Parse Content"** to use AI to extract the specific information

## Configuration

### Llama3 Model Setup

Make sure Ollama is running with the Llama3 model:

```bash
ollama pull llama3
ollama serve
```

The application uses `llama3` by default. You can modify the model in `parse.py`:

```python
model = OllamaLLM(model="llama3")  # Change model name here
```

## API Credentials

This project uses Scraping Browser for reliable web scraping with automatic captcha handling. Update your `SBR_WEBDRIVER` URL in the `.env` file with your Scraping Browser credentials.

## Notes

- The scraping uses chunking to handle large websites efficiently
- Content is cleaned to remove scripts and styling for better AI parsing
- The AI prompt is specifically designed to return only extracted data without extra commentary
- Currently, the Streamlit UI has the core functionality commented out - uncomment the code in `main.py` to enable full functionality

## Future Improvements

- [ ] Add support for multiple LLM models
- [ ] Implement caching for repeated scrapes
- [ ] Add error handling and retry logic
- [ ] Support for exporting parsed data to JSON/CSV
- [ ] Rate limiting to respect website policies
