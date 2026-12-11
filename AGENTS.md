# AGENTS.md

RLM agent wraps the `rlms` library (Recursive Language Models) in a Typer CLI and a FastAPI server with a small web page. The README and `Architecture.md` describe the components.

## Layout

- `src/rlm_agent/`: `cli_app.py` (the `rlm-agent` command), `api_server.py` (FastAPI, `POST /completion`), `runner.py` (resolves the model config and calls `RLM`), `prompt_utils.py` and `prompts/system_prompt.txt` (prompt assembly), `web/` (the page served at `/`).
- `rlm/`: a Git submodule, the user's fork of the `rlm` library (Raghav-56/rlm). It is a uv workspace member that provides the `rlms` dependency, and it has its own `AGENTS.md`. Change it in that repo, not here.
- `tests/`: pytest tests for this package.

## Set up and test

Python 3.12 (`.python-version`) and uv. The submodule URL is SSH. If SSH to GitHub is not set up, fetch it over HTTPS:

```sh
git -c url."https://github.com/".insteadOf=git@github.com: submodule update --init
uv run pytest tests                        # this package's 8 tests
uv run rlm-agent --help
```

pytest comes in through the `rlm` workspace member. Keep the `tests` path: a bare `uv run pytest` also collects the submodule's suite (about 280 tests), and some of those call the real Gemini and OpenRouter APIs, which can incur charges, whenever `GEMINI_API_KEY` or `OPENROUTER_API_KEY` is set. `rlm` loads `.env` on import, so a `.env` file can set them even when your shell does not. Run that suite only after checking that neither key is set in the environment or in any `.env` the loaders can find (in the checkout or its parent directories), unless the user asks for live tests.

The README's `python -m rlm_agent ...` commands do not work: the package has no `__main__.py`. Use the `rlm-agent` script instead, for example `uv run rlm-agent serve --host 127.0.0.1 --port 8000`. The `-p` form calls a model (see below).

There is no CI. Run the tests before you open a PR.

## Running it can cost money and runs model-written code

- Configuration comes from the environment and from `.env` files. Both `src/rlm_agent/` and the `rlm` submodule call python-dotenv's `load_dotenv()`, which searches for a `.env` and does not override variables that are already set. Which file supplies a value depends on where the `.env` files sit, so to be sure what applies, set `MODEL`, `MODAL_NAME` and keys explicitly in the environment. `MODEL` picks the backend and `MODAL_NAME` the model. Never print or commit `.env`, and use `.env.example` only for placeholders.
- `uv run rlm-agent -p "question"`, the interactive prompt and `POST /completion` call the configured model, which can incur charges on the user's API account.
- `runner.py` uses `RLM`'s default `local` environment: Python that the model writes runs with `exec` in this process. Its builtins table still allows `__import__` and `open`, so that code can read files and run commands with your user's permissions. Do not feed it untrusted input on a machine with secrets unless the user asks.
- `serve` binds to `0.0.0.0` unless `--host` or `HOST` says otherwise, and `POST /completion` has no authentication. Anyone who can reach the port can trigger model calls (which can incur charges) and run model-written code on this machine. Use `--host 127.0.0.1` for local checks.
- Starting the server and loading `/` or `/docs` makes no model call.
