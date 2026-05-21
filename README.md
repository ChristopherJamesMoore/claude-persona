# claude-persona

A reusable system-prompt persona for [Claude Code](https://claude.com/claude-code), plus a tiny shell wrapper that prepends it to every prompt.

The persona steers Claude toward terse, senior-engineer behaviour: minimal code, no overengineering, challenges assumptions, asks clarifying questions.

## Files

- `CLAUDE.md` — the persona prompt
- `claude-run` — wrapper script that prepends `CLAUDE.md` to your prompt before calling `claude`

## Install

```sh
git clone https://github.com/ChristopherJamesMoore/claude-persona.git
cd claude-persona

# 1. Persona file
mkdir -p ~/.config/claude
cp CLAUDE.md ~/.config/claude/CLAUDE.md

# 2. Wrapper script
mkdir -p ~/.local/bin
cp claude-run ~/.local/bin/claude-run
chmod +x ~/.local/bin/claude-run

# 3. Make sure ~/.local/bin is on PATH, then alias `claude`
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
echo "alias claude='claude-run'" >> ~/.zshrc
source ~/.zshrc
```

After this, every `claude "..."` invocation runs with the persona prepended.

## Customise

Edit `~/.config/claude/CLAUDE.md` to change the persona. No restart needed — the wrapper re-reads it on each call.

## License

MIT
