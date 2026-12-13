# KLL Spec

The Keyboard Layout Language specification defines key mappings and actions for keyboard firmware. Discuss the specification and ask questions in the [Input Club Discord](https://discord.gg/GACJa4f).

## Read the specification

- [Kiibohd project site](https://kiibohd.com/)
- [Original Input Club KLL article (Wayback Machine)](https://web.archive.org/web/20190414040517/https://input.club/kll/)
- [Latest stable PDF](https://github.com/kiibohd/kll-spec/releases/latest)
- [Published revisions and previews](https://github.com/kiibohd/kll-spec/releases)
- [PDF artifacts from GitHub Actions builds](https://github.com/kiibohd/kll-spec/actions/workflows/pdf.yml)

The public Git history has standalone sources from 0.3a onward. The document also records 0.1, 0.2, 0.2a, 0.2b, 0.2c, 0.3, 0.3c, and 0.5.4, whose standalone sources are absent from the public repository.

## Generate the PDF

Install `latexmk` and TeX Live. On Ubuntu, use the same packages as CI.

```sh
sudo apt-get install latexmk texlive-fonts-extra texlive-latex-extra
```

Build from the repository root.

```sh
latexmk -pdf -interaction=nonstopmode -halt-on-error -file-line-error -outdir=build main.tex
```

Open `build/main.pdf`. Add `-pvc` to rebuild as you edit the source.

GitHub Actions uploads the PDF for branch and PR builds and attaches it to GitHub Releases for tags beginning with `v` and a digit. For example, `v0.5.8` produces `kll-spec-v0.5.8.pdf`. Tags such as `v0.5.8-rc.1` publish as prereleases.
