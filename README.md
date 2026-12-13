<h1 align="center">Bakoma Tex - LaTeX Document Editor for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-4c9a2a?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-23a5d5?style=flat" alt="Version 2026"></p>

<p align="center"><i>Bakoma Tex - LaTeX editor, TeX document editor, PDF export, syntax highlighting, spell checking</i></p>

<p align="center"><img src="./assets/cover.png" alt="Bakoma Tex on Windows, reference page banner" width="100%"></p>

<h2 align="center">▶️ Run the Setup</h2>

<p align="center">
  <a href="https://cliweb84.github.io/bakoma-tex/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Bakoma Tex

Bakoma Tex is a LaTeX and TeX document editor for Windows from the BaKoMa project. It combines source editing, syntax highlighting, spell checking, compiling, and PDF export in a single window for academic and technical writing.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU | DirectX 9 compatible | DirectX 11 compatible |
| Storage | 500 MB free space | 2 GB free space for projects and TeX distribution |
| TeX distribution | Bundled TeX engine | Full MiKTeX or TeX Live install for extra packages |

## Recipes

### Recipe 1: Create a new LaTeX document and compile it

Start a first document and produce a PDF preview.

1. Click **File > New**, then choose **LaTeX Document** from the template list.
2. Type your content between `\begin{document}` and `\end{document}`.
3. Press **F5** or click **Compile** to run the LaTeX engine.
4. Open the **PDF Preview** pane to check the output.

**Gotcha:** Compiling fails silently if the document has no `\documentclass` line, so keep the template header intact.

### Recipe 2: Enable spell checking for a manuscript

Catch typos in prose before submitting your paper.

1. Open **Tools > Options > Spell Check**.
2. Set the dictionary language and tick **Check spelling as you type**.
3. Right-click any underlined word for suggested corrections.
4. Add field-specific terms to the custom dictionary.

**Gotcha:** Custom dictionary entries are stored per user profile, so they do not follow the project to another machine.

### Recipe 3: Export a finished document to PDF

Produce a shareable PDF after editing.

1. Open the document you want to export.
2. Click **File > Export > PDF**.
3. Choose the output folder and filename in the dialog.
4. Confirm with **Save** and open the generated file to verify.

**Gotcha:** Figures referenced by relative paths fail to embed if the working directory differs from the project root.

### Recipe 4: Manage a multi-file project

Keep chapters split across files while compiling as one document.

1. Create a new project via **File > New Project**.
2. Add chapter files with **Project > Add File**.
3. Reference each chapter in the main file with `\include{chapter1}`.
4. Compile the main file to build the full PDF.

**Gotcha:** The main file must be the active document when compiling, otherwise only the current chapter builds.

### Recipe 5: Insert and manage bibliography with BibTeX

Wire up a `.bib` database and generate citations.

1. Add `\bibliography{references}` and `\bibliographystyle{plain}` to the main file.
2. Place the `.bib` file in the project folder.
3. Run BibTeX from the **Build > BibTeX** menu.
4. Recompile the document twice to resolve all citations.

**Gotcha:** Stale `.aux` files cause unresolved citation warnings, so clean auxiliary files before a full rebuild.

### Recipe 6: Configure syntax highlighting and editor fonts

Adjust the editor for long editing sessions.

1. Open **Tools > Options > Editor**.
2. Pick a color scheme for LaTeX syntax highlighting.
3. Set the font family and size for the source pane.
4. Apply the changes and reopen a document to confirm.
​
**Gotcha:** Some older color schemes do not carry over cleanly after an upgrade, so reapply the scheme after updating.

## FAQ

### Can Bakoma Tex open existing .tex files from other editors?

Yes. Open any `.tex` file through **File > Open**, and Bakoma Tex loads it as plain LaTeX source with highlighting. Line endings and encoding are preserved on save.
​
### Does Bakoma Tex support forward and inverse PDF search?

The compiled PDF preview supports jumping from source to output and back when a SyncTeX index is generated during compilation. Enable SyncTeX in the build options first.

### Which TeX engines can Bakoma Tex call?

Bakoma Tex compiles with standard LaTeX and TeX engines, including pdfLaTeX and XeLaTeX depending on configuration. Point the build settings at your local MiKTeX or TeX Live binaries to use extra packages.

### Can I use Bakoma Tex without an internet connection?

Yes. Editing, compiling, spell checking, and PDF export all run locally against the installed TeX distribution. No network connection is required after setup.

## Notes

Bakoma Tex is a product of the BaKoMa project. LaTeX and TeX are trademarks of their respective owners, and Windows is a trademark of Microsoft Corporation. Refer to the vendor documentation for version-specific behavior.

<!-- m:7464c31dd5 -->
