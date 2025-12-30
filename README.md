# LaTeX Project Template

This repository contains a standardized, pre-configured LaTeX environment designed for VS Code. It uses **LuaLaTeX** as the compilation engine to support modern system fonts and Unicode.

We highly recommend running the suite in Ubuntu Linux. For windows users, native installation is possible, but we recommend using WSL instead.

## 1. Prerequisites (The Backend)

You must install a TeX distribution. This provides the compiler (`lualatex`) and packages.

### Linux (Ubuntu/WSL)
The recommended environment. Run the following in your terminal:
```bash
sudo apt update
sudo apt install texlive-full
```
*Note: This is a large download (~5GB). It ensures full Overleaf parity.*

### macOS
Install **MacTeX** via Homebrew. Do not use the smaller BasicTeX, as it lacks essential packages.
```bash
brew install --cask mactex
```
*If you do not have Homebrew, download the MacTeX package from [tug.org/mactex](https://www.tug.org/mactex/).*

### Windows
You have two options. **Option A is recommended** for consistency.

**Option A: TeX Live (Recommended)**
1. Download the `install-tl-windows.exe` from [tug.org/texlive](https://www.tug.org/texlive/acquire-netinstall.html).
2. Run the installer. **Important:** Ensure "Add to PATH" is selected.
3. This process may take 1-2 hours depending on your connection.

**Option B: MiKTeX (Faster, but different)**
1. Download the installer from [miktex.org](https://miktex.org/).
2. Install.
3. **Warning:** MiKTeX installs packages on-the-fly. The first time you compile, it will ask for permission to download dependencies. You must approve these dialogs.

**Restart your computer (or at least VS Code) after installation to ensure the `lualatex` command is recognized.**

---

## 2. Editor Setup (The Frontend)

1. **Install VS Code.**
2. **Open this folder** in VS Code.
3. You will see a prompt: *"This workspace has extension recommendations."* Click **Install All**.
   - If you missed the prompt, go to the Extensions pane, search `@recommended`, and install the workspace recommendations.

### Essential Extensions Included:
*   **LaTeX Workshop:** Core compilation and preview engine.
*   **LTeX:** Grammar and spell checking (LanguageTool).
*   **LaTeX Utilities:** Tools for word counts and formatting.

---

## 3. Usage

### Compilation
The project is configured to auto-build on save.
*   **Manual Build:** `Ctrl + Alt + B`
*   **View PDF:** `Ctrl + Alt + V` (Opens inside VS Code)

### Fonts
This template uses `fontspec`.
*   **Linux:** Ensure fonts are installed via `apt` (e.g., `fonts-croscore` for Carlito).
*   **Windows/Mac:** LuaLaTeX can use any font installed on your system.
*   To change the font, edit `\setmainfont{...}` in `main.tex`.

### Directory Structure
*   `main.tex`: The entry point of your document.
*   `.vscode/settings.json`: **DO NOT DELETE.** Contains the build recipes and project configuration.
*   `.gitignore`: Prevents build artifacts (`.aux`, `.log`, `.pdf`) from polluting the repository.

## 4. Quality Control (Pre-commit)

This repository uses `pre-commit` to ensure code quality and prevent common errors.

### Installation
1.  **Install the tool:**
    *   **Linux/WSL:** `pipx install pre-commit` (or `pip install pre-commit`)
    *   **Mac:** `brew install pre-commit`
    *   **Windows:** `pip install pre-commit`
2.  **Activate the hooks:**
    Run this command in the project root:
    ```bash
    pre-commit install
    ```

Now, every time you run `git commit`, these checks will run automatically. If a check fails (e.g., trailing whitespace), it will fix the file for you. You simply need to `git add` the fixed file and commit again.

## 5. Linting Configuration

This project uses a **`.chktexrc`** file in the root directory as the **single source of truth** for LaTeX linting rules. This ensures that the errors you see in VS Code match exactly what the pre-commit hooks check for.

### How to Configure
To suppress specific warnings, edit the `CmdLine` block in `.chktexrc`. Use the flag `-n<code_number>` to disable a rule.

**Example `.chktexrc`:**
```text
CmdLine
{
    -n8  # Suppress warning 8 (Wrong length of dash)
    -n22 # Suppress warning 22 (Comment not starting at beginning of line)
}
```

*   **VS Code:** The LaTeX Workshop extension automatically detects and respects this file. You do not need to configure arguments in `settings.json`.
*   **Pre-commit:** The `chktex` hook automatically uses these rules when validating your commits.
*   **Reference:** A full list of ChkTeX warning codes can be found in the [ChkTeX Manual](https://ctan.org/pkg/chktex).
