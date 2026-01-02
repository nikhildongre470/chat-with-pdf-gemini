# Chat with PDF using Google Gemini

A Streamlit application that allows you to chat with your PDF documents using Google's Gemini AI model and LangChain.

## Features

- Upload multiple PDF files
- Ask questions about the content
- Get detailed answers powered by Google Gemini Pro
- Uses FAISS for efficient vector storage and retrieval

## Setup Instructions

### 1. Clone the repository
```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
```

### 2. Create a virtual environment
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Set up Google API Key

1. Go to [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Create a new API key
3. Create a `.env` file in the project root
4. Add your API key:
```
GOOGLE_API_KEY=your_api_key_here
```

### 5. Run the application
```bash
streamlit run app.py
```

## Usage

1. Open the application in your browser
2. Upload one or more PDF files using the sidebar
3. Click "Submit & Process" to process the PDFs
4. Ask questions in the text input field
5. Get detailed answers based on the PDF content

## Project Structure
```
├── app.py                 # Main application file
├── requirements.txt       # Python dependencies
├── .env                   # Environment variables (not in repo)
├── .gitignore            # Git ignore file
└── README.md             # Project documentation
```

## Technologies Used

- **Streamlit**: Web interface
- **LangChain**: LLM orchestration framework
- **Google Gemini Pro**: Language model for answers
- **FAISS**: Vector database for similarity search
- **PyPDF2**: PDF text extraction

## Important Notes

- Never commit your `.env` file or API keys to GitHub
- The FAISS index is created locally and should not be committed
- Make sure to enable the Generative Language API in your Google Cloud Console

## License

MIT License

## Contributing

Pull requests are welcome! For major changes, please open an issue first.


## Step 4: Create a `.env.example` file

Create this file to show others what environment variables they need:
```
GOOGLE_API_KEY=your_google_api_key_here