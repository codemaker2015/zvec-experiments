# Zvec Experiments

This workspace contains Jupyter notebooks and supporting files for experiments with RAG (Retrieval-Augmented Generation) using PDF data and simple text data. The primary goal is to demonstrate how to build FAQ-style agents and tools for processing car manuals and similar documentation.

## Contents

- `car_manual_rag.ipynb` - Notebook that shows how to perform RAG using plain text representations of a car manual.
- `car_manual_pdf_rag.ipynb` - Enhanced notebook demonstrating RAG directly from a PDF car manual (`car_manual.pdf`).
- `zvec_faq_agent.ipynb` - Example notebook building an FAQ agent over some dataset (possibly the same or similar) using vector search techniques.
- `car_manual.pdf` - PDF document used in the RAG experiments.
- `screenshots/` - Directory containing images captured during experiments.

## Usage

1. Open the desired notebook in Jupyter or VS Code.
2. Follow the cells sequentially to load data, initialize a vector store, and perform retrieval and generation tasks.
3. Modify or extend the notebooks to experiment with new data sources or models.

## Requirements

- Python 3.x
- Jupyter Notebook or JupyterLab
- Dependencies listed in each notebook (e.g., `zvec`, `sentence-transformers`, `openai`). Install via `pip install` as needed.

## License

This repository is intended for educational and demonstration purposes. Use freely and modify as needed.
