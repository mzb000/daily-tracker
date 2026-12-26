# Contributing to Daily Tracker

Thanks for your interest in contributing. This guide explains how to suggest a change and get it reviewed.

## Before you start

- Search the open issues to check whether your idea or bug has already been reported.
- For a new topic, open an issue first so the change can be discussed before you spend time on it.
- Comment on an issue you would like to work on and wait to be assigned, so two people do not duplicate the same work.

## Setting up locally

1. Fork this repository and clone your fork.
2. Create a virtual environment and activate it.
3. Install the project dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Open the topic folder you want to work on and check that its notebooks and notes load correctly.

## Making a change

1. Create a branch with a short, descriptive name, for example `docs/contributing-guide` or `fix/topic-notes`.
2. Keep each pull request focused on one topic.
3. Follow the style of the surrounding code and documentation.
4. If you change behaviour or add a topic, update the README or the relevant topic notes in the same pull request.
5. Check that any notebook you touched still opens without errors and that links you added point to files that exist.

## Opening a pull request

- Push your branch to your fork and open a pull request against `main`.
- Link the related issue in the description, for example `Closes #7`.
- Explain what changed and why, and note how you checked it.
- Be ready to respond to review comments and to make small follow up changes.

## Reporting problems

When you open an issue, include what you expected to happen, what actually happened, and the steps needed to reproduce it. For documentation problems, link to the file and quote the section that is unclear.
