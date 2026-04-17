# Code Summarizer

## Overview
Code Summarizer is a web-based application designed to help developers quickly understand large and complex codebases. It generates structured summaries for GitHub repositories, individual files, and code snippets using Large Language Models (LLMs).

## Features
- Summarize entire GitHub repositories
- Summarize individual files or code snippets
- Structured and readable output
- Handles large codebases using chunking and map-reduce strategy
- Supports multiple LLMs (LLaMA, Groq APIs)

## Tech Stack
- **Frontend:** React
- **Backend:** FastAPI
- **LLM Integration:** LLaMA, Groq APIs
- **Caching:** Redis (for performance optimization)

## How It Works
1. User provides a GitHub repository link, file, or code snippet
2. The system parses the codebase and breaks it into smaller chunks
3. Each chunk is processed using an LLM to generate summaries (map step)
4. Individual summaries are combined into a final structured summary (reduce step)
5. Results are displayed in the frontend

## Key Concepts
- **Chunking:** Splitting large code into smaller parts to handle LLM token limits  
- **Map-Reduce:** Summarizing chunks individually and combining results  
- **Prompt Engineering:** Ensuring consistent and meaningful summaries  

## Challenges & Improvements
- Maintaining consistency across chunk summaries  
- Optimizing performance for large repositories  
- Future improvement: Better context sharing between chunks  

## Contribution
This project was developed as part of a group project.  
I primarily worked on:
- Backend (FastAPI)
- LLM integration
- Chunking and map-reduce summarization pipeline
- Prompt engineering for consistent outputs

## Setup Instructions

### Backend
```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload

cd frontend
npm install
npm start
