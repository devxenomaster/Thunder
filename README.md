# Thunder — AI Coding Workspace

Thunder is a browser-based AI coding workspace with a ChatGPT-inspired chat layout, configurable OpenAI-compatible LLM endpoint, project-file generation, browser preview for web projects, ZIP export, and one-commit GitHub publishing.

## Run it
Open `index.html` in a modern browser, or serve this folder with a static web server. GitHub Pages can host the static UI.

## Configure
1. Open **Settings → LLM API** and enter API base URL, model ID and API key.
2. Test the connection and save.
3. Open **Settings → GitHub** and enter a Personal Access Token with repository contents read/write permission and a target repository in `owner/repo` format.
4. Save settings.

## Coding workflow
Ask Thunder to create a project. The model is instructed to return a complete file manifest in a `thunder-project` JSON code fence. A valid manifest enables:
- **Live Preview** for HTML entry files in a sandboxed iframe.
- **Open files** to inspect and edit generated files.
- **Download ZIP** to export the complete project.
- **Push to GitHub** to publish all project files in one Git commit.

## Security
This static client app stores LLM keys and GitHub tokens in browser local storage. Anyone with access to that browser profile or a successful same-origin script injection could access them. Use a dedicated least-privilege token, avoid shared devices, and never commit credentials. For production or multi-user use, move secrets and API calls behind a secure backend.

## Limitations
- LLM provider must support OpenAI-compatible `/chat/completions` and streaming.
- Browser preview is for simple HTML/CSS/JS. Framework apps may require a build step; native Android/iOS projects require Android Studio/Gradle or Xcode.
- Thunder does not claim generated code has been compiled or tested.
