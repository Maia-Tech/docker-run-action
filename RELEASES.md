# addnab/docker-run-action Releases

### 5.0.0

- Composite action: runs `docker run` on the runner instead of in a `docker:29` container, so no image is built or pulled from docker.io at job setup.
- Breaking: `::set-output` from the container no longer sets step outputs (write to a mounted file instead). `username`/`password` now log the runner's own Docker client in, and the runner's existing registry logins apply to the image pull. In a job that sets `container:`, the action runs inside that job container, which then needs bash, a Docker CLI and the Docker socket.

### 3.0.0

- Upgrade to docker 20.10 https://github.com/addnab/docker-run-action/pull/12

### 2.0.0

- Added support for networking with other containers [#3](https://github.com/addnab/docker-run-action/pull/3) [#7](https://github.com/addnab/docker-run-action/pull/7)
- Added tests [#7](https://github.com/addnab/docker-run-action/pull/7)

### 1.0.0

- Initial release
