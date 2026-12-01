Added mcp__fetch__fetch.  It is useful because it explains the API.  The permissions are read only because fetch is only read-only

skill is /audit-routes.
The description is 
Audit Express routes against this project's conventions and report violations without changing any files.  It will be caught by matching prompt with description. 

Command is /explain-route and the argument is a route, so in this case $ARGUMENT is POST /users.  Its useful this way you can see the routes that someone else may have added

Headless command is claude -p "List every HTTP endpoint defined in routes/*.js (method + path), then say whether each appears in docs/api.md. Output a short markdown table. Do not modify any files." --allowedTools "Read,Grep,Glob" --max-turns 8 2>&1 | head -40; git status --short
Read, Grep and Glob were locked down

Hook is a PostToolUse and its a react hook which calls lint after a file is edited.   Permissions are Edit|Write