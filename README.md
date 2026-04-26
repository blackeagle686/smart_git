# Smart Git Automator

An automated tool to stage, commit (with AI messages), and push changes every 30 seconds.

## Setup

1. **Install Dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

2. **Configuration**:
   - The script uses a default LongCat API key.
   - If you want to use your own, create a `.env` file or set the `LONGCAT_API_KEY` environment variable.
   - Base URL is set to `https://api.longcat.ai/v1`.

3. **Run**:
   Place `smart_git.py` in the root of your git project and run:
   ```bash
   python smart_git.py
   ```

## Features

- **AI-Powered Commits**: Summarizes your code changes using LongCat AI.
- **Robust Fallback**: If the AI is unavailable, it uses a timestamped message so your work is always saved.
- **Auto-Sync**: Pushes to your current branch every 30 seconds.
- **Portability**: Designed to be dropped into any git repository.

## Important Note
Ensure your git environment is authenticated (e.g., SSH keys or credential helper) so the script can push without prompting for credentials.
