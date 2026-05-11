[![Shipping files](https://github.com/neuefische/ds-ensemble-methods/actions/workflows/workflow-02.yml/badge.svg?branch=main&event=workflow_dispatch)](https://github.com/neuefische/ds-ensemble-methods/actions/workflows/workflow-02.yml)
# Ensemble Methods

In this repo we will have another look at ensemble methods. 

## Task

Please work in pairs through all the notebooks in this particular order:

1. [Voting Methods](1_Voting_Ensemble_Methods.ipynb)
2. [XGBoost Example](2_Applying_XGBOOST.ipynb)
3. [Classification Exercise](3_Comparison_Classification_Algorithms_Exercise.ipynb)
4. [OPTIONAL AdaBoost in Python](4_OPTIONAL_Adaboost_Python.ipynb)

If you get stuck at the exercise you can have a look at the solution notebook in the solution-branch.


## Set up your Environment

This repo contains a requirements.txt file with a list of all the packages and dependencies you will need.

Before you can install `xgboost` in your new environment, you need to install `cmake` if you have not done so yet.

 - Check the **CMake version** by running the following command:
    ```sh
    cmake --version
    ```
    If you haven't installed it yet, begin at `step_1`. Otherwise, proceed to `step_2`.


### **`macOS`** type the following commands : 

- `Step_1:` Update Homebrew and install CMake by running:
    ```sh
    brew update
    brew install cmake
    ```
  Restart your terminal and then check the **CMake version** by running:
     ```sh
    cmake --version
    ```
  If `cmake --version` doesn't display the version, add it to your macOS PATH by following these steps:

  * Find and copy the CMake bin directory on macOS.

    ```sh
    which cmake
    ```
    
  * Edit the .zshrc or a similar .conf file using a text editor like Nano, Vim, or VSCode.

     ```sh
    nano ~/.zshrc
    ```
  * Add the following line to the `.zshrc` file. Make sure to replace `<PATH>` with your CMake path.
    ```sh
    export PATH="<PATH>"
    ```
  * Save and exit the text editor. In nano, you can do this by pressing Ctrl + O, then Enter, and then Ctrl + X to exit.
  * Restart your terminal.
    ```sh
    source ~/.zshrc
    cmake --version
    ```

- `Step_2:` Install the virtual environment and the required packages by running:
  There are two ways to create and activate a new virtual environment for this repo. You can either use the [requirements](requirements.txt) file and run the following commands...

    ```BASH
    pyenv local 3.12.7
    python -m venv .venv
    source .venv/bin/activate
    pip install --upgrade pip
    pip install -r requirements.txt
    ```
  ... or you can use the [`Makefile`](Makefile) included in this repo. The makefile stores a set of bash commands that will be executed when you run the following command in the terminal (make sure you are in the correct folder):
  
  ```BASH
  make setup
  ```
  After creating the environment with the makefile, you still need to activate it by running the `source` command.
  
  *Note: If there are errors during environment setup, try removing the versions from the failing packages in the requirements file.*

### **`Windows`** type the following commands :

- `Step_1:` Update Chocolatey and install CMake by running:
    ```sh
    choco upgrade chocolatey
    choco install cmake
    ```
    Restart your terminal and then check the **CMake version** by running:
  
     ```sh
    cmake --version
    ```
  If `cmake --version` doesn't display the version, add it to your Windows PATH by following these steps:

  * Find and copy the CMake bin directory on Windows.

    The default path is typically `C:\Program Files\cmake\bin`, depending on your CMake version.

  * Open Command Prompt as Administrator:

    * Search for "Command Prompt" in your Start menu.
    * Right-click on "Command Prompt" and select "Run as administrator."

  * Add CMake to `PATH`:

    ```PowerShell
    setx PATH "$($env:PATH);C:\Program Files\cmake\bin"
    ```
  * Close the Administrator Command Prompt window.


  * Open a new terminal and run the following command:
    ```PowerShell
    cmake --version
    ```

- `Step_2:` Install the virtual environment and the required packages by running:

   For `PowerShell` CLI :

    ```PowerShell
    pyenv local 3.12.7
    python -m venv .venv
    .venv\Scripts\Activate.ps1
    python -m pip install --upgrade pip
    pip install -r requirements.txt
    ```

    For `Git-Bash` CLI :
  
    ```BASH
    pyenv local 3.12.7
    python -m venv .venv
    source .venv/Scripts/activate
    python -m pip install --upgrade pip
    pip install -r requirements.txt
    ```
 

**`Note:`**
    If you encounter an error when trying to run `pip install --upgrade pip`, try using the following command:

   ```Bash
   python.exe -m pip install --upgrade pip
   ```

## Data
The data used in this notebook is saved in a `.zip` file. To unzip it, copy the block below into your terminal:

```Bash
unzip data.zip
```
