# Notes on Python

## Virtual environment

Create a virtual environment

```shell
python -m venv .venv
```

Activate a virtual environment

```shell
# On Windows Command Prompt
.venv\Scripts\activate.bat

# On Windows PowerShell
.venv\Scripts\Activate.ps1

# On Unix/Linux/MacOS
source .venv/bin/activate
```

Freeze requirements

```shell
pip freeze > requirements.txt
```

Here you can find a script for activating a virtual environment and install base requirements (run it from the project
directory with `source script-name.sh`):

```bash
#!/bin/bash

python3 -m venv .venv
source .venv/bin/activate

#Suppose that base requirements.txt is in the same directory as the script, we copy it in the current project directory:
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
cp $SCRIPT_DIR/requirements.txt .

pip install -r requirements.txt
```

You can add these two aliases to the `.bashrc` file:

```bash
alias py-new='source ~/py/new-python-project.sh'
alias py-activate='source .venv/bin/activate'
```

## Using Conda with Miniforge

How to install Miniforge so that it will not start anything by default.

1. Download the installer:
```bash
curl -fsSLo Miniforge3.sh \
  "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-$(uname -m).sh"
```

2. Run the installer with the -b option so that the shell initialization will not be executed 
(this example will create the `HOME/miniforge3` folder).
```bash
bash Miniforge3.sh -b -p "$HOME/miniforge3"
```

3. Create an activation script in your `.bashrc` file (or in the initialization file used by your shell):
```bash
conda-activate() {
    source "$HOME/miniforge3/etc/profile.d/conda.sh"
}
```

4. After having initialized a new bash shell, you can start conda:
```bash
conda-activate
conda
```

5. Remove the installer file:
```bash
rm Miniforge3.sh
```
