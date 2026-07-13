---
description: Public-safe compact guidance for this topic
---
# Secret scanner gotcha

Letta Code secret injection scans only the **Bash command arguments string/array** for `$ALL_CAPS_SECRET` references. It does not read invoked script files.

Failure shape: a script contains `curl ... "$API_USER:$API_PASS"`, but the agent runs `bash /path/script.sh`. The scanner sees only `bash` and the path, so the secret env vars are not injected.

Fix: expose the secret names in the command text, for example:

```bash
bash -c 'API_USER=$API_USER API_PASS=$API_PASS /path/script.sh'
# or
env API_USER=$API_USER API_PASS=$API_PASS /path/script.sh
```

Secret names must match the scanner’s all-caps pattern. Tool output scrubbing is separate and redacts literal secret values when seen.
