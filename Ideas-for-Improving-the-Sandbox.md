## Current Problems

* The isolation level of INLOOP depends to a great deal on the way the Docker image is built (`Dockerfile`).
* Each task repository needs to specify its own Docker image.
* Steps to harden the image have to be executed for each image and are not documented.

## Wishlist

* The isolation level should be independent of the task repository.
* INLOOP should include state-of-the-art and up-to-date settings and base images.
* Existing repositories should be able to automatically take advantage of new hardening features in later INLOOP versions.
* INLOOP should provide a test kit to automatically check Docker image for known weaknesses and information leaks (running as root, ro mounts, hidden .git directories, etc).

## Ideas

### More inloop.testrunner tests

- Failures in various components (e.g., crashed docker, crashed x, ...)
- Boundaries (maximum output size, etc.), fork bomb, memory hog, "bad" bytes -> don't use Proc with stdin/stdout and PIPE
- What happens on fork inside container + exit (can we disallow it via ulimit or similar)?
- Queue crash / shutdown while container is running (with infinite loop)
- Maximum file size in /checker/output mount?
- Envvars leaked into containers?
- Sanitized container mount path?

### Keeping up with Docker development

Docker continuously receives new security-related features. There should be a regular audit to confirm we make use of them if applicable

### Docker configuration

* Enable cgroup limits
* Whitelist of kernel caps
* seccomp filter and/or custom AppArmor profiles

### Hardening inside the image

* Run as unprivileged user (already implemented)
* Use alpin linux based images
* Restrict access to nearly all binaries to mitigate information leaks (e.g., `chmod 700` && `chown root`)
* Take advantage of `ulimit` to limit number of processes, file sizes, etc.
* Buffer and limit stdout and stderr streams (`head -c 4096`)
* Java-only: enable the Security Manager (`java -Djava.security.manager`)
* Unmount `/proc` and `/sys` (or `chmod 700`)?

### Replace all shell script and forbid access to interpreters

A very nice feature would be a Go-based static executable as the Docker image entrypoint, which applies above (u)limits and runs the compiler and the resulting program. All interpreters would be removed/disabled (`perl`, `sh`, `dash`, `awk`, etc). There are some minor problems, however, e.g. Ant using `sh`.

### Shifting the Dockerfile away from the task repo

