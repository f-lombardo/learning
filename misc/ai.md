# AI Tools

## OpenCode

### A bash script to run OpencCode with an OpenRouter API Key.

```bash
#!/bin/bash

# You need to have created secret with
# secret-tool store --label="OpenRouter API Key" service OpenRouter type api-key

export OPENROUTER_API_KEY="$(secret-tool lookup service OpenRouter type api-key)"

# --standalone does not use the shared opencode server,
# which does not see the OPENROUTER_API_KEY env var
opencode --standalone "$@"
```


