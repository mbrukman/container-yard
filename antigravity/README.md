# Antigravity

[Antigravity](https://antigravity.google/) is an agentic IDE from Google.

> [!IMPORTANT]
> This configuration is for running a Linux container on Linux, specifically,
> we are running Ubuntu 26.04 in a container on a host also running Ubuntu
> 26.04; if you are trying to run a different version or distribution on the
> host or the container, or if you run this container on another operating
> system, you may have to make some adjustments, but this is beyond the scope
> of this guide.

## Prerequisites

0. Create a file `local.sh` with the vars set at the top of `runner.sh` to
   update them. We discuss some of the key variables to configure below.

1. Install [Antigravity](https://antigravity.google/) IDE, app, or both
   locally.

   To avoid pulling in too many dependencies onto your base system (rather than
   into the container, where they will be needed), we recommend downloading and
   unpacking the tarball.

   For example, you can Antigravity in your `local.sh` for the IDE as follows:

   ```sh
   ANTIGRAVITY_IDE_INSTALL="${HOME}/Downloads/Antigravity IDE"
   ANTIGRAVITY="ide"
   ```

   or as follows for the Antigravity app:

   ```sh
   ANTIGRAVITY_APP_INSTALL="${HOME}/Downloads/Antigravity"
   ANTIGRAVITY="app"
   ```

2. Install Podman:

   ```sh
   sudo apt install podman
   ```

   You can also use Docker if you have that available and prefer it, or another
   container builder and runner tool, which you can override in `local.sh` via:

   ```sh
   CONTAINER_TOOL="docker"
   ```

## Build and run the container

1. Build the container:

   ```sh
   $ ./runner.sh build
   ```

2. Configure your local environment, e.g., Antigravity IDE and/or app install
   directory (as described above), your work directory, etc.

   For example, if you are working on some projects in `${HOME}/projects`
   directory, configure `local.sh` as follows:

   ```sh
   MAPPED_PROJ_DIR="${HOME}/projects"
   ```

3. Start Antigravity IDE inside the container:

   ```sh
   $ ./runner.sh run
   ```

   This will start `tmux` and create 2 tabs: one with a shell, and one running
   Antigravity (IDE or app, depending on your config). To run another command,
   open the other shell inside `tmux`, or create another tab.

   > Note: this will map `$(pwd)/home` as the home directory, which is where
   > Antigravity will store settings (e.g., in directories such as `.gemini`,
   > `.config`, etc.), where you might be downloading files if you open a
   > browser inside your container, etc.
   >
   > This also enables you to switch to other project directories and keep your
   > Antigravity config, package caches, etc. shared across all your
   > Antigravity invocations.

4. If you want to be able to drop into the shell inside the container, before
   Antigravity starts, without `tmux`, run:

   ```sh
   $ ./runner.sh shell
   ```

   To start Antigravity, you can use the shell scripts `antigravity.sh` and
   `antigravity-ide.sh` which are in the home directory inside the container.

   To replicate the behavior above, you would need to use
   `run-tmux-antigravity.sh` which also requires setting the `ANTIGRAVITY` env
   var as described above.
