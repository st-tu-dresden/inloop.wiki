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

### Shifting the Dockerfile away from the task repo

