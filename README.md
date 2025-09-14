# GitHub Issues 🐛 AI Agent

This AI Agent will find relevant GitHub issues for error messages; like this:

    (You ask AI to run some command which fails:)

    error: ...
    
    (You 🤔 analyze, and conclude that it's an "upstream problem".)

    /issue

The Agent will now:

1. Find a relevant GitHub repo
1. Search its issues for something related to the error
1. If nothing found, propose text for creating one;
   it can directly do so - after you confirm

## ♊ Gemini CLI

Create a [GitHub Personal Access Token](https://github.com/settings/personal-access-tokens/new) (PAT),
just for _Public Repositories_ and simply do NOT _Add Permission_ for anything - just a (basic) one.
Then copy/paste it into your `.gemini/.env` with `GITHUB_PAT=github_pat_...`. Now install:

    gemini extensions install https://github.com/enola-dev/github-issue-agent

After you start `gemini` (as usual), use the new `/issue` command, as above.

## 👩‍✈️ Copilot

Blocked by https://github.com/github/github-mcp-server/issues/1084.

## 🕵🏾‍♀️ Enola

**TODO** _Pending https://github.com/enola-dev/enola/issues/1733, THEN update, similarly to https://github.com/enola-dev/git-commit-message-agent ..._ (Maybe using a template?)
