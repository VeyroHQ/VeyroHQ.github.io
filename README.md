# VeyroAI

A static Veyro website and ecosystem dashboard, including a browser-based AI workspace with five model profiles.

## Pages

- `index.html` — Veyro ecosystem dashboard
- `app.html` — Veyro browser model workspace
- `https://veyrohq.github.io/` — Veyro ecosystem dashboard
- `https://veyrohq.github.io/AI/Workspace/` — Veyro AI chat workspace
- `https://veyrohq.github.io/VeyroMath/` — Veyro Math browser toolkit
- `https://veyrohq.github.io/VeyroAI/WorkSpace/` — workspace information and steps
- `Landing/page/`, `AI/WorkSpace/`, `VeyroAI/WorkSpace/`, and `VeyroAI/Ai/Workspace/` remain as compatible aliases

## AI models and privacy

The workspace provides five browser-based model profiles:

- **Veyro Astra 1.3** uses Qwen 3.5 and supports image analysis.
- **Veyro Z 1.3** uses Meta Llama 3.2 1B Instruct as its base model, with medium-speed reply limits. It is text-only and is not a separately trained Veyro foundation model.
- **Veyro 5.2** is a text-only profile powered by the same Llama 3.2 1B Instruct weights as Veyro Z.
- **Veyro 6.2** is an image-capable profile powered by the same Qwen 3.5 weights as Veyro Astra.
- **Veyro 6.3** is an image-capable style profile powered by Qwen 3.5 weights, with stronger step-by-step reasoning and coding instructions.

Veyro 5.2, 6.2, and 6.3 are usable profiles, not separately trained Veyro foundation models and not frontier or GPT models. The selected model downloads on first use; prompts and conversations are processed in the browser and are not sent to an AI API. These profiles do not require API keys. A modern browser and an internet connection are required to load the model and its runtime.

Recent conversations are saved in the current browser's local storage. Users can search, reopen, rename, and delete chats on that device. This is not account-based or cross-device synchronization.

Veyro Math currently includes a local expression calculator, fraction simplifier, one-variable linear equation solver, and descriptive statistics. Calculus, graphing, geometry, and advanced symbolic algebra are not implemented yet.

Veyro Website Maker is available through the AI workspace website mode. It can generate a standalone HTML page, preview it in a sandboxed frame, and download or copy its code. Publishing and custom-domain hosting are not included.

Custom plugins are instruction sets saved in that browser's local storage. They do not execute code or connect to external services.

## Hosting

This site deploys to GitHub Pages on pushes to `main` and uses the repository's standard project-site URL. Enable **Settings → Pages → Build and deployment → GitHub Actions** in the repository if Pages is not already enabled. No custom domain is configured.
