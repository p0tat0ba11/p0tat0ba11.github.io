---
layout: post
title: "Implementing a RAG System with LangChain and Gemini"
date: 2026-11-28
categories: tech
tags: [Python, RAG, LangChain, Gemini]
---

Retrieval-Augmented Generation (RAG) is a technique that combines information retrieval with Large Language Models (LLMs). It uses an embedding model to convert documents into numerical vectors, allowing the system to search for relevant information based on the user's question. The retrieved information is then provided to the LLM as context to generate an answer.

This allows the LLM to generate responses based on external information rather than relying only on its pre-trained knowledge.

In my [GitHub Docs LINE Bot](https://github.com/p0tat0ba11/github-docs-linebot) project, I implemented a RAG system using LangChain and Google's Gemini models to answer questions about GitHub documentation.

The implementation described in this post corresponds to commit [`a938463`](https://github.com/p0tat0ba11/github-docs-linebot/commit/a9384637ed74afd2f48e1f38cb8e785f5a33c92f), titled `feat(rag): implement FAISS vector store and Gemini LCEL QA chain`.

I chose Gemini for this project because the Gemini API provides a free usage tier for supported models. This makes it a practical choice for development and experimentation without having to pay for API usage immediately. Both the embedding and generation models used in this project have free-tier usage available, although usage limits apply. Also, Google may use content submitted through the free tier to improve its products, so make sure to review its data usage terms before sending sensitive information. You can check the [Gemini API pricing page](https://ai.google.dev/gemini-api/docs/pricing) for the latest details.

First, I use `load_github_documents()` from `github_loader.py` to load documentation from GitHub repositories in a readable text format.

Before building the retrieval system, we need to split the documents into smaller chunks. I use `RecursiveCharacterTextSplitter` from LangChain to split the documents based on a prioritized list of separators while trying to preserve the original text structure.

There are two important parameters:

- `chunk_size`: The maximum size of each chunk. I set it to 1000 characters.
- `chunk_overlap`: The number of overlapping characters between consecutive chunks. I set it to 200 to preserve context between chunks.

The resulting chunks are stored in `document_chunks`.

```python
documents = load_github_documents()

splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000,
    chunk_overlap=200
)

document_chunks = splitter.split_documents(documents)
```

Next, I use `GoogleGenerativeAIEmbeddings` with Gemini as the embedding model. It converts the document chunks into numerical representations called vectors or embeddings. These vectors capture semantic information and allow the system to compare the meaning of different text chunks.

After generating the embeddings, I use FAISS (Facebook AI Similarity Search) to build a vector store from `document_chunks`. FAISS is designed for efficient similarity search and clustering of dense vectors, making it suitable for retrieving relevant document chunks.

```python
embeddings = GoogleGenerativeAIEmbeddings(
    model="gemini-embedding-2"
)

vectorstore = FAISS.from_documents(
    document_chunks,
    embeddings
)
```

After creating the vector store, I use `as_retriever()` to turn it into a retriever. When a user submits a question, the retriever uses the same embedding model to convert the query into a vector. It then searches the vector store for similar vectors and retrieves the most relevant document chunks. In this project, I set `k = 3`, so the retriever returns the three most similar chunks as context for the LLM to generate an answer.

```python
retriever = vectorstore.as_retriever(
    search_kwargs={"k": 3}
)
```

After setting up the retriever, we need an LLM to generate answers. I use `ChatGoogleGenerativeAI` from LangChain to initialize the Gemini model.

```python
llm = ChatGoogleGenerativeAI(
    model="gemini-3.6-flash"
)
```

Now, we can build the question-answering chain using LangChain Expression Language (LCEL).

First, I use `ChatPromptTemplate` to define the prompt. It instructs the LLM to answer questions based strictly on the retrieved context. If the answer is not available in the context, the LLM is instructed to respond with "I don't have enough information to answer that."

For the QA chain, I use the retriever to search for relevant documents and `format_docs()` to combine their contents into a single string. Meanwhile, `RunnablePassthrough()` passes the user's original question to the prompt.

Finally, the prompt and retrieved context are passed to the Gemini LLM to generate an answer. I also use `StrOutputParser()` to extract the generated response as plain text.

```python
prompt = ChatPromptTemplate.from_template(
    """Answer the question based strictly on the following context.
If the answer is not in the context, say "I don't have enough information to answer that."

Context:
{context}

Question: {question}
"""
)

def format_docs(docs):
    return "\n\n".join(
        doc.page_content for doc in docs
    )

qa_chain = (
    {
        "context": retriever | format_docs,
        "question": RunnablePassthrough()
    }
    | prompt
    | llm
    | StrOutputParser()
)
```

Finally, we can test the RAG system by passing a question to `qa_chain.invoke()`.

For example, I use the following question to test whether the system can retrieve relevant information from the documents:

```python
example_query = "What is the main topic of the documents?"

result = qa_chain.invoke(example_query)

print(f"Query: {example_query}\nAnswer: {result}")
```

The system retrieves the three most similar document chunks from FAISS and provides them as context to Gemini. Gemini then generates an answer based on the retrieved information.

That's the whole RAG pipeline! By combining LangChain, FAISS, and Gemini, we can build a question-answering system that retrieves relevant information from external documents and uses it to generate answers.

For a more detailed explanation of the overall RAG development process, you can also refer to [Building a RAG System with LangChain and FastAPI: From Development to Production](https://www.datacamp.com/tutorial/building-a-rag-system-with-langchain-and-fastapi) on DataCamp. It provides a more comprehensive walkthrough, covering the RAG pipeline from document loading and processing to retrieval and answer generation, as well as integrating the system with FastAPI. Although its code examples use OpenAI, the article provides a useful reference for understanding the overall process.

Hope this post helps you understand how to implement a basic RAG system with LangChain and Gemini!