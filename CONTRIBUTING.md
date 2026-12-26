# Contributing to daily-tracker

Thank you for your interest in contributing. This repository collects numbered machine learning study folders, each with notebooks and supporting material, plus a `progress.json` file that tracks overall progress.

## Before you start

- Search the existing issues and pull requests to check whether your idea or fix is already being discussed.
- For a large change, such as a new study folder or a reorganisation of existing folders, open an issue first so the scope can be agreed before you spend time on it.
- Keep each pull request focused on one topic, one folder, or one fix.

## Setting up

1. Fork the repository and clone your fork.
2. Create a branch with a descriptive name, for example `docs/fix-readme-links` or `notebooks/04-supervised-learning-examples`.
3. Create a virtual environment and install the dependencies:

   ```bash
   python -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```

   On Windows, activate the environment with `.venv\Scripts\activate` instead.

4. Open the notebooks with Jupyter and run the cells from top to bottom to confirm they work in a clean environment.

## Working on notebooks

- Follow the existing numbered folder naming pattern, for example `04-supervised-learning`.
- Restart the kernel and run all cells before committing, so the saved outputs match the code.
- Clear very large outputs and avoid committing datasets, model checkpoints, or other large binary files. Link to the data source instead and explain how to obtain it.
- Do not commit credentials, API keys, or personal data. Read secrets from environment variables.
- Add any new Python dependency to `requirements.txt` and mention it in your pull request description.

## Updating progress

If your change adds or completes study material, update `progress.json` in the same pull request so the tracked progress stays accurate. Keep the existing structure and formatting of the file.

## Submitting a pull request

1. Commit your changes with a clear message, for example `docs: clarify notebook setup steps`.
2. Push your branch to your fork.
3. Open a pull request against the `main` branch of this repository.
4. Describe what changed, why it changed, and how you tested it. For notebook changes, note which notebooks you re-ran.
5. Respond to review feedback by pushing further commits to the same branch.

## Reporting problems

When reporting a broken notebook or an error in the material, include the folder and notebook name, the cell that fails, the full error message, and your Python version. This makes the problem much easier to reproduce and fix.
