# LangChain: RAG and Advanced Chaining Tutorial

This repository contains a comprehensive Jupyter Notebook that provides a hands-on guide to building a question-answering system using Retrieval-Augmented Generation (RAG) and exploring various chaining strategies with the LangChain framework.

---

## 📖 Overview

The notebook walks through the fundamental components required to build an application that can answer questions based on a custom document. It starts by setting up a RAG pipeline and then dives deeper into different types of chains to build more complex workflows.

---

## ✨ Key Concepts Covered

* **Word Embeddings**: Converting text into numerical vectors using OpenAI's embedding models.
* **Text Splitting**: Strategically chunking large documents for effective processing.
* **Vector Stores**: Storing and retrieving embeddings efficiently using **ChromaDB**.
* **Retrievers**: Performing similarity searches to find relevant document chunks.
* **Retrieval-Augmented Generation (RAG)**: Building a `RetrievalQA` chain to answer questions from a document.
* **Chain Types**: Experimenting with different chain types for question-answering:
    * `map_reduce`
    * `refine`
    * `map_rerank`
* **Chaining Strategies**:
    * **LLMChain**: The fundamental building block for interacting with LLMs.
    * **SimpleSequentialChain**: Linking two chains together in a simple sequence.
    * **SequentialChain**: Creating complex workflows with multiple inputs and outputs.

---

## 🛠️ Technologies Used

* **LangChain**: The core framework for developing applications powered by language models.
* **OpenAI**: Used for generating text embeddings and powering the language models (`gpt-3.5-turbo`).
* **ChromaDB**: An open-source embedding database used as the vector store.
* **Tiktoken**: A fast BPE tokenizer for use with OpenAI models.
* **Jupyter Notebook**: For interactive code execution and documentation.

---

## 🚀 Getting Started

Follow these steps to set up and run the project on your local machine.

## 📝 Notebook Structure
The notebook is divided into two main parts:

* **Retrieval-Augmented Generation (RAG)**: This section covers loading a document, splitting it into chunks, creating embeddings, storing them in ChromaDB, and using the RetrievalQA chain to answer questions about the document.

* **Chaining Strategies**: This section demonstrates how to create more advanced workflows by connecting multiple LLM calls. It provides examples for LLMChain, SimpleSequentialChain, and the more flexible SequentialChain.
