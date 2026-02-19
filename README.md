# Doc-Brief: AI-Powered PDF Summarization Tool

![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=Streamlit&logoColor=white)
![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)

Doc-Brief is an intelligent document summarization application that uses the LaMini-Flan-T5-248M language model to generate concise summaries of PDF documents.

## Features

- 📄 Upload and view PDF documents directly in the app
- ✨ AI-powered summarization using state-of-the-art language models
- 🎨 Clean, responsive interface with two-column layout
- ⚡ Automatic model optimization with device mapping
- 💾 Local caching for improved performance

## Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/yourusername/document-summarization
.git
   cd document-summarization

   ```
2. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

Run the application:

```bash
streamlit run app.py
```

In your web browser:

- Upload a PDF file using the file uploader
- Click the "Summarize" button
- View the original document and AI-generated summary side by side

## Technical Details

### Model Architecture
- **Base Model:** LaMini-Flan-T5-248M from MBZUAI
- **Tokenizer:** T5Tokenizer
- **Inference:** PyTorch with automatic device mapping

### Document Processing
- PDF text extraction using `PyPDFLoader`
- Text chunking with `RecursiveCharacterTextSplitter`
- Summarization pipeline with configurable length parameters

### Configuration
You can modify these parameters in `app.py`:

```python
# Text processing
chunk_size = 170       # Character length for text chunks
chunk_overlap = 70     # Overlap between chunks

# Summarization
max_length = 500       # Maximum summary length
min_length = 70        # Minimum summary length
```

## Requirements
- Python 3.8+
- See `requirements.txt` for complete dependency list

## Troubleshooting

### Common Issues

**Model loading errors:**
- Ensure you have a stable internet connection for the first run
- Check available disk space (~1GB required for model cache)
- Verify Hugging Face token if using private models

**Performance optimization:**
- For GPU acceleration, ensure CUDA is properly configured
- Reduce chunk sizes for large documents

![Document uploading interface  Interface ](interface/Doc-brief.png "Document uploading interface")
