# `⚡ Evidence.dev Podman Quick Guide`

This guide uses the **`evidencedev/devenv:latest`** (Full) image and your two dedicated manifest files.

## `1. 📂 New Project Setup (Run Once)`

Use the standard `podman run` command with the **`--init`** argument to initialize project files in an **empty** host directory.

1. `Prep`: Create a new, empty host directory: `mkdir my-new-project`.

2. `Run Initialization`: Execute `podman run` with the volume mount (`-v`) and the `--init` flag. Replace `/path/to/my-new-project` with your actual host path.

```

podman run -it --rm  
\-v /path/to/my-new-project:/evidence-workspace:Z  
evidencedev/devenv:latest --init

```

*Result*: The container installs dependencies and starts the server. Stop with `Ctrl+C`.

## `2. 🏗️ Daily Development / Maintenance`

Use your two dedicated manifest files (`evidende-run-pod.yaml` and `evidence-build-pod.yaml`) for all subsequent phases.

| Phase | Action | Command to Run | 
| ----- | ----- | ----- | 
| **`Daily Run (Fastest)`** | For daily coding when dependencies are stable. | `podman kube play evidende-run-pod.yaml` | 
| **`Maintenance / Rebuild`** | To force a full `npm install` (after dependency changes or troubleshooting). **MUST** be run after Step 3. | `podman kube play evidence-build-pod.yaml` | 

## 3. `Prep (Maintenance Only)`
To ensure a clean build before running `evidence-build-pod.yaml`, delete dependencies on the host: `rm -rf <DIR>/node_modules <DIR>/.evidence`.
