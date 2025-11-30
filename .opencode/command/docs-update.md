---
description: Update the linked codebases to the latest version
agent: build
---

# Update Command

This command updates all the linked codebases (effect, neverthrow, opencode, opentui and river repositories) to their latest versions by updating the git submodules.

You will need to run the following commands in this directory: `~/www/agents`

## Instructions

Execute the following git submodule commands to update each repository:

1. **Update all submodules at once**

   ```bash
   git submodule update --remote --recursive
   ```

2. **Or update individual submodules:**

   ```bash
   # Update Effect repository
   git submodule update --remote resources/effect
   
   # Update neverthrow repository
   git submodule update --remote resources/neverthrow
   
   # Update opencode repository
   git submodule update --remote resources/opencode
   
   # Update opentui repository
   git submodule update --remote resources/opentui
   
   # Update river repository
   git submodule update --remote resources/river
   ```

Each command will fetch the latest changes from the upstream repository and update the submodule to the latest commit. There should be no conflicts, if there are ask the user what they want to do.
