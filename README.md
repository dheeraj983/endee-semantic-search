# Semantic News Search using Endee Vector Database

## Problem Statement
Traditional keyword search fails to find articles by meaning.
This project uses vector embeddings to search 500 news articles semantically.

## Tech Stack
- Endee Vector Database (cosine similarity search)
- HuggingFace Transformers (all-MiniLM-L6-v2)
- AG News Dataset (500 articles)
- Google Colab + Google Drive

## How Endee is Used
- Vectors are upserted with metadata (text, label)
- Cosine similarity queries return top-K results
- Supports semantic queries like "space exploration" finding NASA articles

## Setup Instructions
1. Open git_project.ipynb in Google Colab
2. Run all cells in order
3. Mount Google Drive when prompted

## Results
See sample_results.json for example query outputs
