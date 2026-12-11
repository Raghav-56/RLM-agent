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
uv run --with pytest pytest tests          # 8 tests, well under a second
uv run rlm-agent --help
```

pytest is not a declared dependency, hence `--with pytest`. Plain `pytest` without the `tests` path also collects the submodule's own suite (about 280 tests, 30 s).

The README's `python -m rlm_agent ...` commands do not work: the package has no `__main__.py`. Use the `rlm-agent` script instead, for example `uv run rlm-agent serve --host 127.0.0.1 --port 8000`. The `-p` form calls a model (see below).

There is no CI. Run the tests before you open a PR.

## Running it costs money and runs model-written code

- Configuration comes from the environment and from a `.env` file. For normal CLI and server runs, `load_dotenv()` in `cli_app.py` and `runner.py` searches upward from those modules' directory and loads the first `.env` it finds, whatever the working directory. Normally that is this checkout's root `.env`, but a `.env` closer to those modules wins, and without any `.env` in the checkout the search continues into parent directories and can load one from outside it. Under a debugger, in an interactive session or in a frozen app, python-dotenv starts from the working directory instead. Variables already set in the environment take precedence. `MODEL` picks the backend and `MODAL_NAME` the model. Never print or commit `.env`, and use `.env.example` only for placeholders.
- `uv run rlm-agent -p "question"`, the interactive prompt and `POST /completion` call the configured model, which spends the user's API credit.
- `runner.py` uses `RLM`'s default `local` environment: Python that the model writes runs with `exec` in this process. Its builtins table still allows `__import__` and `open`, so that code can read files and run commands with your user's permissions. Do not feed it untrusted input on a machine with secrets unless the user asks.
- `serve` binds to `0.0.0.0` unless `--host` or `HOST` says otherwise, and `POST /completion` has no authentication. Anyone who can reach the port can spend model credit and run model-written code on this machine. Use `--host 127.0.0.1` for local checks.
- Starting the server and loading `/` or `/docs` makes no model call.
