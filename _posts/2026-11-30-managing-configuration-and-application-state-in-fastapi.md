---
layout: post
title: "Managing Configuration and Application State in FastAPI"
date: 2026-11-30
categories: tech
tags: [Python, FastAPI, Pydantic]
---

When building an application with FastAPI, we often need to manage different types of data, such as configuration settings, application-wide resources, and request-specific information. Understanding where to store each type of data helps keep the application organized and prevents unnecessary use of global variables.

In this post, I'll explain how I manage configuration settings using Pydantic, initialize application resources using `app.state`, and distinguish them from `request.state` and context variables.

## Immutable Configuration with Pydantic

According to the Cambridge Dictionary, *immutable* means "not changing, or unable to be changed."

For application configuration, we generally want values to remain unchanged after they have been loaded. For example, API credentials and other configuration settings should not be accidentally modified while the application is running.

In my [GitHub Docs LINE Bot project](https://github.com/p0tat0ba11/github-docs-linebot/commit/04af579dbe6e50b23c20a2ce2e15c4d554e8c59d), I use Pydantic's `BaseSettings` to load environment variables from a `.env` file and validate the required credentials.

I also keep the application's configuration constants in the same configuration module so that they can be managed in one place.

Here's how I define my `Settings` class:

```python
from pydantic import Field, field_validator
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    # LINE Messaging API
    line_channel_access_token: str = Field(min_length=1)
    line_channel_secret: str = Field(min_length=1)

    # Google Gemini
    google_api_key: str = Field(min_length=1)

    # Optional GitHub Authentication
    github_token: str | None = None

    @field_validator(
        "line_channel_access_token",
        "line_channel_secret",
        "google_api_key",
        mode="before",
    )
    @classmethod
    def validate_credentials(cls, value):
        if isinstance(value, str):
            value = value.strip()
        return value

    model_config = SettingsConfigDict(
        env_file=".env",
        env_file_encoding="utf-8",
        extra="ignore",
        frozen=True,
    )

settings = Settings()
```

The `Settings` class inherits from `BaseSettings`, which allows Pydantic to read environment variables and validate their values.

I use `Field(min_length=1)` to ensure that the required credentials are not empty. The `field_validator` also removes leading and trailing whitespace before validation.

The `github_token` is optional because the application can still access public GitHub repositories without authentication.

One important setting is `frozen=True`. This makes the settings model immutable by preventing normal attribute reassignment after initialization. It helps protect configuration values from accidental modifications during application execution.

## Managing Application State with app.state

Besides configuration settings, an application may need to initialize resources that are shared across multiple requests.

For example, my LINE Bot needs a RAG pipeline to process user questions. Since initializing the pipeline involves loading documents, generating embeddings, and creating a FAISS vector store, I don't want to initialize it every time a user sends a request.

Previously, I stored the RAG chain in a global variable:

```python
rag_chain = None

@asynccontextmanager
async def lifespan(app: FastAPI):
    global rag_chain
    rag_chain = initialize_rag_pipeline()
    yield rag_chain
```

However, using a global variable makes application state harder to manage, especially when the application grows.

Instead, FastAPI provides `app.state`, which allows us to store arbitrary data associated with the application instance.

I moved the RAG chain initialization into the application's lifespan and stored it in `app.state`:

```python
@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.rag_chain = initialize_rag_pipeline()
    yield
```

The lifespan context manager initializes the RAG pipeline when the application starts. The resource remains available through `app.state.rag_chain` while the application is running.

This means multiple requests can access the same initialized RAG pipeline without creating a new instance for every request.

## Understanding request.state

Although `app.state` and `request.state` have similar names, they serve different purposes.

In FastAPI, `app.state` stores data associated with the entire application instance, while `request.state` stores temporary data associated with an individual HTTP request.

For example, if we need to store information that is only relevant while processing a particular request, we can use `request.state`. This information is available through that request object and is not intended to be shared as application-wide state.

Therefore, I use `app.state` for resources such as the RAG pipeline, while `request.state` is more suitable for request-specific information.

## Understanding Context Variables (contextvars)

Another way to manage request-specific data in Python is through `contextvars`.

Context variables provide a way to store data that is automatically available throughout the current execution context without explicitly passing it through every function.

They are particularly useful in asynchronous applications, where multiple requests may be processed concurrently. Each asynchronous execution context can maintain its own context variable values, helping prevent request-specific data from being mixed between tasks.

Unlike `request.state`, which is accessed through the request object, context variables can be accessed from functions that do not have direct access to the request object.

However, context variables are not automatically populated by FastAPI. We need to set their values ourselves, typically through middleware or other request-processing logic.

## Conclusion

Understanding the differences between configuration settings, application state, request state, and context variables helps us manage data more effectively in FastAPI.

In my project, I use Pydantic's `BaseSettings` with `frozen=True` to manage immutable configuration, and `app.state` to store the RAG pipeline shared across requests.

For request-specific information, `request.state` and Python's `contextvars` provide different approaches depending on how the data needs to be accessed.

Hope this post helps you understand how to manage configuration and application state in FastAPI!