# Building the documentation

The site is built with [MkDocs](https://www.mkdocs.org) and
[Material for MkDocs](https://squidfunk.github.io/mkdocs-material/). Run the commands from the root of the repository.

## Requirements

To compile the documentation, Python3 and pip should be installed in your system.

### Install the dependencies

Use a virtual environment to keep them apart from the rest of your system:

=== "Linux and macOS"

    ```sh
    python3 -m venv .venv
    source .venv/bin/activate
    # Install required dependencies
    pip install -r requirements-docs.txt
    ```

=== "Windows (PowerShell)"

    ```powershell
    py -m venv .venv
    .venv\Scripts\Activate.ps1
    # Install required dependencies
    pip install -r requirements-docs.txt
    ```

## Preview the documentation site

```sh
mkdocs serve
```

The site is served at <http://127.0.0.1:8000> while the command is running.

## Build the documentation site

```sh
mkdocs build --strict
```

The documentation will be built into the `site/` folder of your workspace.
