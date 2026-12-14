# Project documentation

This folder explains the project-specific Docker work and gives developers a
practical starting point. The root [README](../README.md) remains the upstream
Spring PetClinic guide; these documents describe this checkout's container
setup.

## Documents

- [How to run the application](RUN.md): prerequisites, environment selection,
  startup, logs, verification, and shutdown commands.
- [Implementation notes and status](IMPLEMENTATION_NOTES.md): what was
  inspected and built, how the services connect, and current verification
  status.

## Current state

The project plan in `plansImplementation/Plan1.md` is implemented in the
Dockerfile, Compose configuration, environment templates, and ignore rules.
Follow [RUN.md](RUN.md) to prepare local values and run it. Docker build and
runtime verification status is recorded in [IMPLEMENTATION_NOTES.md](IMPLEMENTATION_NOTES.md).
