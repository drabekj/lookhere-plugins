# LookHere

Bug-repro recorder for AI agents. Your coding agent records the bug: video, steps, voiceover, console and network, in one recording. Engineers and their agents read it with the CLI or MCP, or open it by share link.

- Install the CLI: `npm install -g @lookhere/cli` (records the repro on your computer)
- Remote MCP: `https://api.lookhere.dev/mcp` (reads cloud recordings, sign in with your LookHere account)
- Docs: https://lookhere.dev/docs/ - Support: https://lookhere.dev/support - Privacy: https://lookhere.dev/privacy

## Where data goes

- Recording stays on your computer (`~/.lookhere/recordings`) until you run `lookhere upload`. Upload sends it to `api.lookhere.dev`, the same service as the MCP server.
- Voiceover: the CLI sends the narration text to AWS Polly only when your own AWS credentials work. Else it uses macOS `say` on your computer.
- Details: https://lookhere.dev/privacy

License: MIT
