# Type-Safety Documentation Agents 

This is a really clever way to get better coding agent responses for libraries and frameworks, inspired by the work done by Ben Davis in his repository, [.better-coding-agents](https://github.com/bmdavis419/.better-coding-agents).

Basically you just clone the entire source repo for the library/framework as a git submodule, and then you can ask the agent to search the codebase for the answer to a question, and it works really well.

This project has this setup for:

- Effect-TS/effect
- supermacro/neverthrow
- @sst/opencode
- @sst/opentui
- bmdavis419/river

## getting started

1. clone the repo into your home directory, it should be called `~/www/agents` (if I use it on a different machine that doesn't have this `www` directory, I just create a branch for it. `m` branch is setup to work with my home server.
2. copy paste the following command into opencode (while it's open in your home directory)

And now you have slash commands for these libraries/frameworks in opencode. With it, you get a special agent in opencode that can search the codebase for the answer to a questions rleated to these repositories.

_I also included the color theme I like ported to opencode as well lol_

````md
# Init Command

This command sets up opencode commands and agents on the user's machine. It works as an upsert operation - updating existing files or creating new ones as needed.

## Instructions

Execute the following steps to initialize the configurations:

### 1. Setup OpenCode Configuration

Create the OpenCode directories if they don't exist and copy all files from @.opencode/:

```bash
# Create directories if they don't exist
mkdir -p ~/.config/opencode/agent
mkdir -p ~/.config/opencode/command
mkdir -p ~/.config/opencode/themes

# Copy agent files
cp -u ~/www/agents/.opencode/agent/*.md ~/.config/opencode/agent/

# Copy command files
cp -u ~/www/agents/.opencode/command/*.md ~/.config/opencode/command/

# Copy theme files
cp -u ~/www/agents/.opencode/themes/*.json ~/.config/opencode/themes/
```

## Notes

- The `cp -u` flag ensures existing files are only overwritten if the source is newer
- All necessary parent directories will be created if they don't already exist
- After setup, users can run OpenCode commands from their respective directories
````
