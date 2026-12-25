# Simpian Smartphones Assistant

One AI assistant for the customers, employees and managers of a fictional smartphone retailer. Everyone
uses the same model, but the code decides what each role can see and do.

**Status:** early development. The code is private for now.

## The idea

A model can be talked out of its instructions, so access rules should not depend on the prompt. In this
project, permissions are checked in code and in the database before the model sees any data.

## Planned

- Role-based access for customers, employees and managers
- Answers that cite the company rule book (RAG)
- Tools for orders and refunds, with approval checks
- Prompt injection tests and a repeatable evaluation set
- A fine-tuned Qwen3-8B compared with the original model
- A chat interface and live demo

## Built with

Python, FastAPI, PostgreSQL with pgvector, and Docker.

Simpian Smartphones, its people and its data are fictional.
