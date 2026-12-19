# Smart PDF Chat

An early Python project for asking questions about PDF documents. The repository currently contains a [dependency list](requirements.txt). Document ingestion, retrieval and a chat interface have yet to be implemented.

## Prepare the environment

In an activated virtual environment, run

```sh
python -m pip install -r requirements.txt
python -m pip check
```

This checks installed package compatibility. There is no application entry point yet.

## Proposed first example

Use a short public PDF with a known answer. Extract text with pypdf, retain page numbers, index passages with FAISS and retrieve a passage through LangChain. A useful first test would check whether the answer cites the correct page and handles a question the PDF cannot answer.
