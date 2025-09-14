# GitHub Issues 🐛 AI Agent

This AI Agent will find a relevant GitHub issue e.g. for an error message in context. If you request it, it can also create a new one about it; like this:

    (You ask AI to run some command which fails:)

    error: ...
    
    (You 🤔 analyze, and conclude that it's an "upstream problem".)

    /issue

    (Agent now tries to find relevant GitHub repo,
     and searches its issues for something related to error.
     Of nothing found, it will propose text for creating one,
     and can directly do so - after you confirm.)

The agent will now 

## ♊ Gemini CLI

Create a [GitHub Personal Access Token](https://github.com/settings/personal-access-tokens/new) (PAT),
just for _Public Repositories_ and simply do NOT _Add Permission_ for anything - just a (basic) one;
then copy/paste it into your `.gemini/.env` with `GITHUB_PAT=github_pat_...`. Then install this:

    gemini extensions install https://github.com/enola-dev/github-issue-agent

and now start `gemini` as usual, and use the new `/issue` command for this, as above.

## 👩‍✈️ Copilot

Blocked by https://github.com/github/github-mcp-server/issues/1084.

## 🕵🏾‍♀️ Enola

**TODO** _Pending https://github.com/enola-dev/enola/issues/1733, THEN update, similarly to https://github.com/enola-dev/git-commit-message-agent ..._ (Maybe using a template?)
