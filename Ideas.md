### Minor enhancements

- Moar Category metadata -> description
- Task import: global allowed_file_types
- transient Task.disabled attribute which takes precedence over pubdate/deadline (not in `meta.{yml,json}`)
- use `django_import_export` for bonus point checkout
- management script to delete dangling docker containers, maybe (optional) email notification

### Floating pubdates and deadlines

- pubdate as a "timedelta with constraints"
- dynamic deadlines per category
- examples: `$term_start plus 1 week`, `monday 12:00, $term_start plus 2 weeks`
- Parse using https://github.com/vlasovskikh/funcparserlib and https://github.com/sighingnow/parsec.py.

### inloop.stats app

Metrics:
- Passed solutions per user
- How many trials for a successful solution

### inloop.review app

Review other people's solutions, comment on their source code and give it a grade.

### Improved testing

- failures in various components (e.g., crashed docker, crashed x, ...)
- boundaries (maximum output size, etc.), fork bomb, memory hog, "bad" bytes -> don't use Proc with stdin/stdout and PIPE
- what happens on fork inside container + exit (can we disallow it via ulimit or similar)?
- queue crash / shutdown while container is running (with infinite loop)
- maximum file size in /checker/output mount?
- envvars leaked into containers?
- sanitized container mount path?