# 🤖 LLM-and-ODC

Evaluation of Large Language Models (LLMs) to classify software vulnerability fixes using Orthogonal Defect Classification (ODC).

## 📚 Installation and Dependencies

It is highly recommended to use a virtual environment to manage dependencies.

**1. Create the virtual environment:**

From the project root, run:

```bash
python -m venv .venv
```

**2. Activate the virtual environment:**

- On **Windows (PowerShell)**:

  ```powershell
  .venv\Scripts\activate
  ```

- On **macOS/Linux**:

  ```bash
  source .venv/bin/activate
  ```

**3. Install dependencies:**

Once the virtual environment is active, run:

```bash
pip install -r requirements.txt
```

This command installs all required third-party libraries in their respective versions.

**4. Install the project in editable mode:**

From the project root, run:

```bash
pip install -e .
```

This installs the local project in editable mode, making its packages (such as `functions`) accessible to Python without manually configuring `PYTHONPATH` or modifying `sys.path`.

Changes to the source files are immediately reflected, so reinstalling the project is not necessary after every modification.

## 🚀 Running Scripts

Scripts can be executed directly from the project root:

```bash
python src/scripts/trustdev_analyzer.py
```

On Windows, you can also use:

```powershell
python .\src\scripts\trustdev_analyzer.py
```

## ⚙️ Environment Configuration (.env)

This project connects to a remote API endpoint to access language models, meaning no local LLM installation is required.

Create a `.env` file in the root directory of the project to configure the connection and your GitHub token.

Example:

```env
GITHUB_TOKEN=your_github_token
CHAT_ENDPOINT=http://your-server:80/api/chat
CHAT_API_NAME=your_username
CHAT_API_PASSWORD=your_password
```

**Important:** Do not commit the `.env` file or expose your credentials. Make sure it is included in `.gitignore`.