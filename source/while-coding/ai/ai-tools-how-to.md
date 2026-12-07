# AI how to

## how to set up a local instructions file for all coding agents

### windows

- ctrl+r and go paste `%USERPROFILE%\`
- 
- create a new text file under `.agents` with name `AGENTS.instructions.md `. This file name is imp because GH copilot recognizes it.
- in that file paste your rules, like
  ```
  # Global Developer Instructions
  ## Git Commit Rules
  When creating or suggesting Git commits, strictly follow these rules:
  - **No AI attribution:** Never add `Co-Authored-By` trailers or mention any AI assistant in commit messages.
  - **Sign-off & GPG/SSH signature:** Always run `git commit` with both `-s` (sign-off) and `-S` (cryptographic signature), e.g., `git commit -s -S -m "..."`.
  - **Conventional Commits:** Follow the Conventional Commits specification (`<type>(<optional scope>): <description>`), using standard types such as `feat`, `fix`, `docs`, `style`, `refactor`, `test`, or `chore`.
  - **Subject length limit:** Keep the entire commit subject line strictly under 50 characters.
  ```
- Open the CLAUDE.md and paste below. All new claude sessions will start using the rules from AGENTS.md
  ```
  # instructions

  refer @C:/Users/dhava/.agents/AGENTS.instructions.md
  ```
- To setup for GH copilot
  - Open VS code, press ctrl+shift+p, open settings.json and paste the JSON below in it
    ```
    "chat.instructionsFilesLocations": {
      "C:\\Users\\dhava\\.agents": true
    }
    ```
- Now when you update this file, the Claude and GH copilot will follow it in newer sessions.
