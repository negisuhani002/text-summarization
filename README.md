# Text Summarization Using T5 Transformer

## Overview
This project implements an abstractive text summarization system using a fine-tuned T5-small Transformer model from Hugging Face.

The project covers data preprocessing, tokenization, Transformer fine-tuning using Hugging Face Trainer, summary generation, and a FastAPI-based web application for generating summaries.

## Environment
- Base Model: `t5-small`
- Dataset: SAMSum
- Task: Abstractive Text Summarization
- Architecture: Encoder-Decoder Transformer
- Framework: Hugging Face Transformers
- Goal: Generate concise summaries from input text and conversations.

## Technologies Used
- Python
- PyTorch
- Hugging Face Transformers
- Pandas
- FastAPI
- HTML/CSS
- Jupyter Notebook

## Project Workflow

### 1. Data Loading and Sampling
- Loaded the SAMSum dataset containing dialogues and their corresponding summaries.
- Selected 4,000 training samples and 500 validation samples.
- Used random sampling with a fixed random state for reproducibility.

### 2. Data Preprocessing
- Removed HTML tags and unnecessary whitespace.
- Replaced line breaks with spaces.
- Converted text to lowercase.
- Cleaned both dialogues and their corresponding summaries.

### 3. Tokenization
- Used the T5 tokenizer to convert text into token IDs.
- Set maximum input sequence length to 512 tokens.
- Set maximum target sequence length to 150 tokens.
- Applied padding and truncation to maintain consistent sequence lengths.

### 4. Model Fine-tuning
- Loaded the pretrained T5-small model using `T5ForConditionalGeneration`.
- Used Hugging Face Trainer for fine-tuning.
- Configured training for 6 epochs.
- Used a batch size of 8 for training and evaluation.
- Applied weight decay of 0.01 and 500 warmup steps.
- Performed evaluation and model checkpoint saving after each epoch.

### 5. Model Saving and Loading
- Saved the fine-tuned model and tokenizer using `save_pretrained()`.
- Reloaded the saved model and tokenizer for inference.
- Kept the trained model files locally rather than including them in the repository.

### 6. Summary Generation
- Preprocessed and tokenized input text.
- Generated summaries using the fine-tuned T5 model.
- Used beam search with 4 beams for summary generation.
- Decoded the generated tokens into readable text.

### 7. Web Application
- Developed a FastAPI backend for text summarization.
- Integrated the fine-tuned T5 model for generating summaries.
- Created an HTML-based user interface for submitting text and viewing generated summaries.
- Ran the application locally.

## Key Learnings
- Understanding Encoder-Decoder Transformer architecture.
- Fine-tuning pretrained language models using Hugging Face Transformers.
- Working with the SAMSum dataset for dialogue summarization.
- Understanding tokenization, padding, and truncation.
- Using Hugging Face Trainer for model training.
- Saving and loading fine-tuned Transformer models.
- Generating summaries using beam search.
- Integrating a fine-tuned NLP model into a FastAPI application.

## Conclusion
This project provided practical experience in fine-tuning Transformer models for abstractive text summarization. It also demonstrated how a trained NLP model can be integrated into a FastAPI web application to create an end-to-end text summarization system.
