Dpilomová práce 

## Requirements & Building

You need a working installation of:

- `texlive`
- `latexmk`
- `biber`
- `make`

Full thesis can be built by running `make`.

All make targets:

| Target     | Description                                              |
|------------|----------------------------------------------------------|
| `pdf`      | Build the entire thesis                                  |
| `clean`    | Remove all build files except the output PDF             |
| `cleanall` | Remove all build files including the output PDF          |
| `vlna`     | Run `vlna` for adding Czech & Slovak non-breaking spaces |
| `remake`   | Runs `cleanall`, `vlna` and `pdf` targets                |

The default make targets are `vlna`, `pdf` and `clean`.

## Resources

- [ISO 690 biblatex style](https://mirrors.nic.cz/tex-archive/macros/latex/contrib/biblatex-contrib/biblatex-iso690/biblatex-iso690.pdf)
- [ISO 690 biblatex examples](https://github.com/michal-h21/biblatex-iso690/blob/master/biblatex-iso690-examples.bib)

[regulations]: https://wwwmod.pedf.cuni.cz/udeska/files/opatreni_dekana/opad_28_2024_prace_opr.pdf
[template]: https://wwwmod.pedf.cuni.cz/udeska/files/opatreni_dekana/opad_28_2024_priloha_1_bakalarska_prace.docx
