This Wiki page is an informal collection of ideas (enhancements, new features, ...) for INLOOP.

### Optional task parts

Exclude certain parts of a task (e.g., a bonus task) under certain conditions. Example for Ant and Java: exclude compiling and executing a unit test file such as `BonusTaskTest.java`.

### Minor bugs and annoyances

* `make help` stopped working after setting `SHELL := bash`
* Python-Markdown seems to have a memory leak: the task detail view gets slower over time and the Gunicorn workers begin to accumulate more and more memory (sometimes even swapping)
* The password reset token doesn't invalidate after first use (+ test case)
* We probably don't need jQuery (our TLS config excludes older browsers anyway)

### Minor enhancements

- Create `StudentDetails` object when `User` is created
- Category metadata -> description
- Task import: global allowed_file_types
- Transient Task.disabled attribute which takes precedence over pubdate/deadline (not in `meta.{yml,json}`)
- Use `django_import_export` for bonus point checkout
- Management script to delete dangling docker containers, maybe (optional) email notification

### Floating pubdates and deadlines

- Regard pubdate as a "timedelta with constraints"
- Dynamic deadlines per category
- Examples: `$term_start plus 1 week`, `monday 12:00, $term_start plus 2 weeks`
- Parse using https://github.com/vlasovskikh/funcparserlib and https://github.com/sighingnow/parsec.py.

### inloop.editor app

Online code editor with syntax highlighting?

### inloop.stats app

Metrics:
- Passed solutions per user
- How many trials for a successful solution

### inloop.review app

Review other people's solutions, comment on their source code and give it a grade.

### Exhaustive inloop.testrunner tests

- Failures in various components (e.g., crashed docker, crashed x, ...)
- Boundaries (maximum output size, etc.), fork bomb, memory hog, "bad" bytes -> don't use Proc with stdin/stdout and PIPE
- What happens on fork inside container + exit (can we disallow it via ulimit or similar)?
- Queue crash / shutdown while container is running (with infinite loop)
- Maximum file size in /checker/output mount?
- Envvars leaked into containers?
- Sanitized container mount path?