
# Use Python 3.12 with uv installed
FROM ghcr.io/astral-sh/uv:python3.12-bookworm-slim

# Set working directory
WORKDIR /app

COPY apps/api ./apps/api

ENV UV_COMPILE_BYTECODE=1

# Python and uv configuration
ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1
ENV PYTHONDONTWRITEBYTECODE = 1
# ENV UV_LINK_MODE=copy
# ENV PYTHONPATH="/app/src"

# Copy dependency files
COPY pyproject.toml uv.lock ./
COPY README.md ./

# Install dependencies without installing the project yet
RUN --mount=type=cache,target=/root/.cache/uv \
    uv sync --frozen --no-dev --package api

# Copy your source code
# COPY src/ ./src/

# Install your project
# RUN --mount=type=cache,target=/root/.cache/uv \
#     uv sync --frozen --no-dev

# Add virtual environment to PATH
ENV PATH="/app/.venv/bin:$PATH"
ENV PYTHONPATH="/app/apps/api/src:$PYTHONPATH"

# Create a non-root user
RUN addgroup --system app && \
    adduser --system --ingroup app app && \
    chown -R app:app /app

# Switch to non-root user
USER app

# Streamlit port
# EXPOSE 8501

EXPOSE 8000

WORKDIR /app/apps/api/src

# Run your application
CMD ["uvicorn", "api.app:app", "--host", "0.0.0.0", "--port","8000","--reload"] 