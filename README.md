## BlogBoard – AI Blog & AI News Generator

BlogBoard is a small AI-powered pipeline that automatically generates markdown blog posts and AI news digests, then drops them straight into a static frontend.

The backend uses **LangGraph** and **Groq** to turn structured topic data into ready-to-publish articles, while the frontend is a simple static site (HTML/CSS/JS) that renders everything from markdown and JSON metadata.

---

## Features

- **Automated article generation**: Generate long‑form blog posts for domains like ML, DL, NLP, CV, Generative AI, and more.
- **AI news pipeline**: Optional AI news mode to aggregate and summarize recent AI news into markdown posts.
- **Static frontend**: Pre-generated markdown files are rendered by a lightweight static site in `frontend/`.
- **Configurable schedule**: Control when articles are generated using `backend/schedule.json`.
- **Dry run mode**: Preview the full pipeline without making any LLM calls or writing files.

---

## Project Structure

- **`backend/`**: LangGraph pipeline and configuration for article + AI news generation.
  - `run.py` – CLI entrypoint for running the generator.
  - `graph/` – LangGraph graphs and nodes for blogs and AI news.
  - `config/config.py` – Global config (domains, model, directories).
  - `data/input/` – Topic definitions for each domain (`*.json`).
  - `prompts/` – LLM prompt templates for articles and AI news.
  - `schedule.json` – Per‑date schedule for what to generate.
- **`frontend/`**: Static website that displays generated content.
  - `index.html`, `category.html`, `post.html`
  - `blogs/` – Generated markdown posts and `articles.json` index files.
  - `css/`, `js/` – Presentation and behaviour.
- **Root files**
  - `pyproject.toml` – Python project & dependency metadata.
  - `uv.lock` – Lockfile for the `uv` package manager (optional).
  - `.env.example` – Example environment variables.
  - `.github/workflows/*` – GitHub Actions for scheduled generation and static hosting.

---

## Prerequisites

- **Python**: >= **3.13** (as specified in `pyproject.toml`)
- **Groq API key** (for LLM calls)
- Optional but recommended: [`uv`](https://github.com/astral-sh/uv) for fast, isolated Python environments.

---

## Setup

1. **Clone or copy the project** (if you have not already).

2. **Create and activate a virtual environment** (pick one method):

   Using `uv` (recommended):

   ```bash
   uv sync
   ```

   Or with `python -m venv`:

   ```bash
   python -m venv .venv
   .venv\Scripts\activate  # Windows
   # source .venv/bin/activate  # macOS/Linux

   pip install -e .
   ```

3. **Configure environment variables**:

   - Copy `.env.example` to `.env` in the project root.
   - Edit `.env` and set at least:

   ```bash
   GROQ_API_KEY=your_groq_key_here
   ```

4. **(Optional) Review config and schedule**:

   - Domains, model name, and paths: `backend/config/config.py`
   - What gets generated on which date: `backend/schedule.json`

---

## Running the Generator Locally

From the project root, with your virtual environment activated:

### Generate today’s article (IST)

```bash
python backend/run.py
```

### Generate for a specific date

```bash
python backend/run.py --date 2026-03-07
```

### Dry run (no LLM calls, no file writes)

```bash
python backend/run.py --dry-run
```

### Run AI News pipeline instead of a blog article

```bash
python backend/run.py --ainews
```

You can combine flags, for example:

```bash
python backend/run.py --date 2026-03-07 --ainews --dry-run
```

When the generation succeeds, new markdown files and updated `articles.json` files will be written into `frontend/blogs/<domain>/`.

---

## Frontend: Viewing Generated Content

The frontend is a static site; you can open it in a browser or serve it with any static file server:

- Open `frontend/index.html` directly in your browser, **or**
- Serve the `frontend/` folder with a simple HTTP server, e.g.:

  ```bash
  cd frontend
  python -m http.server 8000
  ```

Then visit `http://localhost:8000` in your browser.

If you are using GitHub Pages, the workflows under `.github/workflows/` can build and deploy this frontend automatically.

---

## Configuration & Customization

- **Topics / domains**: Edit or add JSON files under `backend/data/input/`.
- **Prompts**: Update `backend/prompts/*.txt` to change the writing style or structure.
- **Scheduling**: Modify `backend/schedule.json` to control which domain/date pairs should be generated.
- **Model & generation settings**: Tweak `MODEL`, `TEMPERATURE`, `MAX_TOKENS`, and `WORDS_PER_MINUTE` in `backend/config/config.py`.

---

## Troubleshooting

- **`GROQ_API_KEY` errors**: Ensure `.env` exists in the project root and contains a valid key.
- **Python version issues**: Verify that your Python interpreter is at least 3.13.
- **No article generated for a date**: Check `backend/schedule.json` and note that some dates (e.g., Sundays) may be intentionally skipped.

---

## License

This project is licensed under the terms of the license in `LICENSE`.

 <a href="https://kalyanm45.github.io/BlogBoard-AI-Blog-Generator/">BlogBoard — Autonomous AI Article Generator</a>

<p align="center"> <img src="https://img.shields.io/github/license/KalyanM45/BlogBoard-AI-Blog-Generator?style=ROUND" alt="License" /> <img src="https://img.shields.io/github/stars/KalyanM45/BlogBoard-AI-Blog-Generator?style=ROUND" alt="Stars" /> <img src="https://img.shields.io/github/forks/KalyanM45/BlogBoard-AI-Blog-Generator?style=ROUND" alt="Forks" /> <img src="https://img.shields.io/github/issues/KalyanM45/BlogBoard-AI-Blog-Generator?style=ROUND"alt="Issues" />
</p>

## About The Project

BlogBoard is an end-to-end, fully automated blogging platform. It autonomously schedules, writes, formats, and publishes deep-dive technical articles on Machine Learning and Artificial Intelligence directly to a fast, static frontend website.

Powered by **LangGraph** for stateful workflow execution and **Groq** for blazing-fast LLM inference, it ensures that high-quality, zero-fluff, production-grade articles are generated and deployed automatically via **GitHub Actions**.

## Library Requirements

 - Python 3.12+
 - langgraph>=0.2.20
 - groq>=0.11.0
 - python-dotenv>=1.0.1
 - uv (for dependency management)

## Getting Started

This will help you understand how you may give instructions on setting up your project locally.
To get a local copy up and running follow these simple example steps.

## Installation Steps

### Installation from GitHub

Follow these steps to install and set up the project directly from the GitHub repository:

1. **Clone the Repository**
   - Open your terminal or command prompt.
   - Navigate to the directory where you want to install the project.
   - Run the following command to clone the GitHub repository:
     ```bash
     git clone https://github.com/KalyanM45/BlogBoard-AI-Blog-Generator.git
     ```

2. **Create a Virtual Environment** (Recommended)
   - It's a good practice to create a virtual environment to manage project dependencies. Run the following command:
     ```bash
     uv venv
     ```

3. **Activate the Virtual Environment**
   - Activate the virtual environment based on your operating system:
       ```bash
       # On Linux/Mac:
       source .venv/bin/activate
       # On Windows:
       .venv\Scripts\activate
       ```

4. **Install Dependencies**
   - Navigate to the project directory:
     ```bash
     cd BlogBoard-AI-Blog-Generator
     ```
   - Run the following command to install project dependencies:
     ```bash
     uv pip install -r backend/requirements.txt
     ```

5. **Run the Project**
   - Start the backend pipeline by running the appropriate command:
     ```bash
     python backend/run.py
     ```

6. **Access the Project**
   - Serve the frontend locally using Python's built-in HTTP server:
     ```bash
     python -m http.server 8000 --directory frontend
     ```
   - Open a web browser and navigate to `http://localhost:8000`.


## API Key Setup

To use this project, you need an API key from Groq to power the Large Language Model inference. Follow these steps to obtain and set up your API key:

1. **Get API Key:**
   - Visit the Groq Console at [console.groq.com](https://console.groq.com/).
   - Follow the instructions to create an account and obtain your API key.

2. **Set Up API Key:**
   - Create a file named `.env` in the project root.
   - Add your API key to the `.env` file:
     ```dotenv
     GROQ_API_KEY=your_api_key_here
     ```

   **Note:** Keep your API key confidential. Do not share it publicly or expose it in your code.<br>

## Contributing

Contributions are what make the open-source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

• **Report bugs**: If you encounter any bugs, please let us know. Open up an issue and let us know the problem.

• **Contribute code**: If you are a developer and want to contribute, follow the instructions below to get started!

1. Fork the Project
2. Create your Feature Branch
3. Commit your Changes
4. Push to the Branch
5. Open a Pull Request

• **Suggestions**: If you don't want to code but have some awesome ideas, open up an issue explaining some updates or improvements you would like to see!

#### Don't forget to give the project a star! Thanks again!

## License

This project is licensed under the [MIT License](https://opensource.org/licenses/MIT) - see the [LICENSE](LICENSE) file for details.<br>

## Acknowledgements

We'd like to extend our gratitude to all individuals and organizations who have played a role in the development and success of this project. Your support, whether through contributions, inspiration, or encouragement, has been invaluable. Thank you for being a part of our journey.