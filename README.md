# 📄 PDF Outline Extractor

A powerful Python tool that automatically extracts hierarchical outlines from PDF documents using intelligent pattern recognition and structural analysis. Supports multiple languages including English, Japanese, Chinese, Korean, Hindi, and Tamil.

## ✨ Features

- **🌐 Multilingual Support**: Recognizes heading patterns in multiple languages and scripts
- **🧠 Intelligent Pattern Recognition**: Advanced regex patterns identify headings at different levels
- **🔍 Smart Filtering**: Automatically filters out headers, footers, and repetitive elements
- **📊 Hierarchical Output**: Generates perfectly structured JSON outlines with proper nesting
- **⚡ High Performance**: Uses PyMuPDF for efficient PDF parsing and ujson for fast JSON operations
- **🎯 Precision Extraction**: Accurately identifies document structure and content hierarchy

## 🚀 Quick Start

### Installation

```bash
pip install -r requirements.txt
```

### Usage

#### Basic Usage
```python
from extract_outline import PDFOutlineExtractor

# Initialize extractor
extractor = PDFOutlineExtractor()

# Extract outline from PDF
outline = extractor.extract_outline("document.pdf")

# Automatic JSON output in /app/output/ directory
```

#### Batch Processing
```bash
# Place PDFs in input directory and run
python extract_outline.py
```

## 📋 Supported Heading Patterns

### English & Numeric Formats
- `1. Chapter Title` → H2
- `1.1 Section Title` → H3
- `1.1.1 Subsection Title` → H4
- `Chapter I: Introduction` → H2
- `INTRODUCTION` → H2

### International Language Support
- **Japanese**: `第1章 タイトル`, Kanji, Hiragana, Katakana patterns
- **Chinese**: `第一节 标题`, Simplified and Traditional characters
- **Korean**: Complete Hangul script recognition
- **Hindi**: Full Devanagari script support
- **Tamil**: Native Tamil script patterns

## 📊 Output Structure

```json
{
  "title": "Document Title",
  "children": [
    {
      "level": "H2",
      "text": "Chapter 1: Introduction",
      "page": 1,
      "children": [
        {
          "level": "H3", 
          "text": "1.1 Overview",
          "page": 2,
          "children": [
            {
              "level": "H4",
              "text": "1.1.1 Background", 
              "page": 3
            }
          ]
        }
      ]
    }
  ]
}
```

## 🔧 Advanced Configuration

### Custom Pattern Recognition
```python
# Add your specific heading patterns
self.patterns = [
    (r"^Custom\s+Pattern\s+\d+.*", "H2"),
    (r"^Special\s+Format.*", "H3"),
    # Existing patterns...
]
```

### Smart Filtering Control
```python
# Customize what gets filtered
self.exclusion_patterns = [
    r"^Company\s+Confidential$",
    r"^Internal\s+Document.*",
    # Default filters...
]
```

## 🏗️ How It Works

### 1. **Document Intelligence**
- Analyzes complete document structure
- Identifies and maps repetitive elements
- Categorizes content by page position

### 2. **Pattern Matching Engine** 
- Applies sophisticated multilingual regex patterns
- Evaluates font characteristics and formatting
- Maintains content quality through smart filtering

### 3. **Hierarchy Construction**
- Builds nested structure with proper relationships
- Tracks precise page locations
- Ensures logical heading flow

### 4. **Output Optimization**
- Generates clean, structured JSON
- Preserves international character encoding
- Provides ready-to-use hierarchical data

## 📦 Dependencies

```txt
pymupdf  # High-performance PDF processing
ujson    # Ultra-fast JSON operations
```

## 🎯 Use Cases

- **Document Analysis**: Extract structure from research papers, reports, manuals
- **Content Management**: Organize large document collections
- **Navigation Systems**: Build interactive table of contents
- **Data Processing**: Convert PDF structure to structured data
- **Automation**: Integrate with document processing pipelines

## 📁 Project Structure

```
pdf-outline-extractor/
├── extract_outline.py      # Core extraction engine
├── requirements.txt        # Dependencies
├── input/                 # Source PDFs
└── output/               # Generated JSON outlines
```

## 🌟 Key Advantages

- **Zero Configuration**: Works out-of-the-box with intelligent defaults
- **Production Ready**: Handles complex real-world documents
- **Scalable**: Processes single files or entire directories
- **International**: Native support for major world languages
- **Extensible**: Easy to add custom patterns and filters

## 📈 Performance Highlights

- Processes documents of any size efficiently
- Memory-optimized streaming extraction
- Fast batch processing capabilities
- Reliable structure recognition

## 🚀 Getting Started

1. **Install dependencies**: `pip install -r requirements.txt`
2. **Place PDFs** in the input directory
3. **Run extraction**: `python extract_outline.py`  
4. **Access results** in JSON format from output directory

## 🛠️ Integration Example

```python
import ujson
from extract_outline import PDFOutlineExtractor

def process_document(pdf_path):
    extractor = PDFOutlineExtractor()
    outline = extractor.extract_outline(pdf_path)
    
    # Use the structured outline data
    return outline

# Process multiple documents
documents = ["doc1.pdf", "doc2.pdf", "doc3.pdf"]
outlines = [process_document(doc) for doc in documents]
```

## 📄 License

Open source - free to use and modify for any purpose.

---

**Ready to extract perfect outlines from your PDFs!** 🎉
