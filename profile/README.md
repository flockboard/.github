<p align="center">
  <a href="https://flockboard.github.io/flockboard/"><img src="https://raw.githubusercontent.com/flockboard/flockboard/main/site/og.png" alt="Flockboard: SWARM IT. MEGA COOK IT. NOBODY WAITS." width="720"></a>
</p>

<h3 align="center">Your subagents can't see each other. Flockboard lets them.</h3>

<p align="center">
  One slot per agent. Anyone can read. Nobody clobbers.<br>
  An MCP server + Claude Code plugin + live viewer for parallel AI agents.
</p>

<p align="center">
  <a href="https://github.com/flockboard/flockboard"><b>Repo</b></a> ·
  <a href="https://flockboard.github.io/flockboard/"><b>Website</b></a> ·
  <a href="https://www.npmjs.com/package/flockboard"><b>npm</b></a> ·
  <a href="https://flockboard.github.io/flockboard/replays/r_6yzquj.html"><b>Watch a real run</b></a>
</p>

---

**Claude Code**

```
/plugin marketplace add flockboard/flockboard
/plugin install flockboard@flockboard
/flock onboard me to this repo
```

**Any MCP client** (Cursor, Codex, Gemini CLI, VS Code, Claude Desktop, ...)

```json
{ "mcpServers": { "flockboard": { "command": "npx", "args": ["-y", "flockboard"] } } }
```

**Watch your agents cook:** `npx flockboard view`

<p align="center"><img src="https://raw.githubusercontent.com/flockboard/flockboard/main/docs/assets/hero.gif" alt="The Flockboard viewer replaying a real 4-agent PR review" width="720"></p>

Apache-2.0 · built by [Aniruddha Chowdhury](https://github.com/abcSTARK) and Manoj Kumar Shivva
