# GitHub Actions Workflows

## AI PR Review

This workflow automatically triggers when a Pull Request is opened, synchronized, or reopened.

### Setup Instructions

1. **Add GitHub Secrets:**
   - Go to your repository Settings → Secrets and variables → Actions
   - Add the following secrets:
     - `AI_AGENT_URL`: The URL of your AI agent endpoint
       - For local development: `http://localhost:9000/v1/a2a/7cecc802-82ee-4153-86fd-c31f4e81c182`
       - For production: Use your ngrok URL or production endpoint
     - `AI_AGENT_TOKEN`: Your Archestra API token (e.g., `archestra_14f2***`)

2. **How it works:**
   - When a PR is created or updated, the workflow:
     - Fetches the PR details and diff
     - Sends the code changes to the AI agent for review
     - Posts a comment on the PR confirming the review has been initiated
     - The AI agent analyzes the code and provides feedback

3. **For Local Testing:**
   - Use ngrok to expose your local agent:
     ```bash
     ngrok http 9000
     ```
   - Update the `AI_AGENT_URL` secret with the ngrok URL

4. **What the AI Reviews:**
   - Code quality and best practices
   - Potential bugs and security issues
   - Performance considerations
   - Architecture and design patterns
