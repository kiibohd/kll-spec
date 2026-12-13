# KLL Spec

The Keyboard Layout Language specification defines key mappings and actions for keyboard firmware. Discuss the specification and ask questions in the [Input Club Discord](https://discord.gg/GACJa4f).

## Read the specification

- [Latest stable PDF](https://github.com/kiibohd/kll-spec/releases/latest)
- [Published revisions and previews](https://github.com/kiibohd/kll-spec/releases)
- [PDF artifacts from GitHub Actions builds](https://github.com/kiibohd/kll-spec/actions/workflows/pdf.yml)

The revision history in the document also records drafts that have no standalone source snapshot in the public repository. The release archive lists the revisions available as individual PDFs.

## Generate the PDF

Install `latexmk` and TeX Live. On Ubuntu, the CI build uses these packages:

```sh
sudo apt-get install latexmk texlive-fonts-extra texlive-latex-extra
```

From the repository root, run:

```sh
latexmk -pdf -interaction=nonstopmode -halt-on-error -file-line-error -outdir=build main.tex
```

Open `build/main.pdf`. Add `-pvc` to rebuild as you edit the source.

GitHub Actions uploads the PDF for branch and PR builds and attaches it to GitHub Releases for tags beginning with `v` and a digit. For example, `v0.5.8` produces `kll-spec-v0.5.8.pdf`. Tags such as `v0.5.8-rc.1` publish as prereleases.
