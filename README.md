# Code Agent

A minimal AI coding agent built in Go, implemented following the guide at [https://ampcode.com/notes/how-to-build-an-agent](https://ampcode.com/notes/how-to-build-an-agent).

The agent uses Claude (claude-sonnet-4-5) and can read files, list directory contents, and edit files in your working directory via a conversational CLI interface.

## Prerequisites

- [Go](https://go.dev/dl/) 1.25 or later
- An [Anthropic API key](https://console.anthropic.com/)

## Installation

Clone the repository and install dependencies:

```bash
git clone <repo-url>
cd code-agent
go mod download
```

## Configuration

Export your Anthropic API key as an environment variable:

```bash
export ANTHROPIC_API_KEY=your_api_key_here
```

## Running

```bash
go run main.go
```

You'll be greeted with a prompt where you can type instructions in plain English. The agent has access to three tools:

- **read_file** — read the contents of a file
- **list_files** — list files and directories at a given path
- **edit_file** — create or edit a text file

Press `Ctrl-C` to exit.

## Example

```
Welcome to the Coding Agent (ctrl-c to exit)
You: list the files in this directory
Assistant: ...
You: read main.go and explain what it does
Assistant: ...
You: create a file called hello.go with a hello world program
Assistant: ...
```
