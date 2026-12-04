# template-research-statement

## Cover letters (reorganized December 2026)

Two root files, both compiled with XeLaTeX from the repository root:

- `cover-letter.tex` produces one letter. Set the program on its
  `\Program` line (for example `\providecommand{\Program}{citp}`); the
  available names are listed at the top of the file.
- `cover-letters-overview.tex` shows every letter at once: dummy letterhead,
  shared content with `[placeholders]`, one block of identifiers and specific
  paragraphs per application, shared ending.

The content they pull from is in `cover-letters/`:

| File | Purpose |
| --- | --- |
| `cover-letters/shared.tex` | The content shared by all letters, in four `\ifcase` parts: starting paragraph, previous research, future work, and ending. The research and future-work paragraphs are condensed from the research statement (`tex/2_current_work.tex`, `tex/3_future_work.tex`). Edit once, every letter updates. |
| `cover-letters/format.tex` | Northwestern letterhead, typography, footer, and `\MakeCoverLetter`. |
| `cover-letters/body/<id>.tex` | One per application, in two parts. Fields (`\ifLetterSetup` branch): recipient, salutation, and the identifiers used in the shared opening (`\ProgramName`, `\StartTerm`, and `\FitPhrase`, one full sentence that closes the opening). Text (`\else` branch): one paragraph on the specific fit with the program or lab. |

Letters on the [application tracker](https://docs.google.com/spreadsheets/d/1tbn0dQ7_AQ-DJlG4hPgbSU0k6vb4RYJt8DK7s_K24vc/edit),
in deadline order: `citp`, `cornell`, `simons-resolution`, `princeton-nam`,
`sail`, `dartmouth`. `jhu` (deadline December 11, not on the tracker) uses the
shared paragraphs too. The Cornell, SAIL, and Dartmouth postings do not list a
cover letter, so those three are optional. `reglab` predates the
shared file: it sets `\LetterStandalonetrue` and its text part is the full
original letter. It appears at the end of the overview.

To add a letter, copy a `body/<id>.tex`, list its name in `cover-letter.tex`,
and add a `\ProgramBlock{<id>}` line to `cover-letters-overview.tex`. Each
letter is: salutation, three shared paragraphs, one fit paragraph, shared
ending. It fits one page only if the fit paragraph stays within 8 lines (about
790 characters, 115 to 130 words) and the opening within 7; the shared research
and future-work paragraphs currently fill their last lines, so adding words
there adds a line to every letter.

The letter text is read from the files at the spot where it is typeset, not
stored in macros, so SyncTeX works: in VS Code with LaTeX Workshop, Cmd+click
text in the PDF to jump to its line in `shared.tex` or the body file, and
Cmd+Option+J to go from a source line to the PDF. Text that comes from a field
(recipient, salutation, the three identifiers) jumps to the root file instead.

```sh
latexmk -xelatex cover-letter.tex
latexmk -xelatex cover-letters-overview.tex
```

To build a letter without editing the file, pass the program on the command
line:

```sh
latexmk -xelatex -outdir=output/build/cover-letters -jobname=jhu -usepretex='\def\Program{jhu}' cover-letter.tex
```

Faculty named in the new letters are proposed connections drawn from program
and faculty pages checked on December 4, 2026, not confirmed mentoring
arrangements: Kleinberg and Joachims (Cornell); Lombrozo, Russakovsky, and
Griffiths (Princeton NAM); Brunskill, Hashimoto, and Yang (SAIL); Chang and Singh
(Dartmouth, named in the posting). The Simons letter names the Institute's
research pods instead of individuals.

## Johns Hopkins DSAI application version (November 2026)

All research statement versions use `research-statement.tex`. Select the
version using the two switches near the top of that file:

| Version | JHU switch | DSI switch |
| --- | --- | --- |
| JHU (default) | `\jhuversiontrue` | `\dsiversionfalse` |
| UChicago DSI | `\jhuversionfalse` | `\dsiversiontrue` |
| Original | `\jhuversionfalse` | `\dsiversionfalse` |

Enabling both versions produces a configuration error. JHU-specific spacing,
page breaks, footer, and bibliography formatting are conditional in the shared
entry point. The JHU narrative remains in `tex/jhu-version/`.

The JHU cover letter body is `cover-letters/body/jhu.tex`; select `jhu` in
`cover-letter.tex` (see the cover letters section above).

The [Interfolio posting](https://apply.interfolio.com/196237), checked directly
on November 15, 2026, requests a cover letter, CV, research statement
**(1–2 pages preferred)**, and two reference letters. It does not state that
references are excluded from the preferred length. This draft therefore uses
**two pages including references**, with a **one-page cover letter**.
The deadline is **December 11, 2026, at 11:59 p.m. Eastern Time**. The
[program](https://ai.jhu.edu/careers/postdoctoral-fellowship-program/) begins
in Fall 2027 and is intended to span two years, with second-year renewal
conditional on performance, funding, and relevant research.

The adaptation retains decision-theoretic complementarity as the core agenda,
uses scientific review as the immediate application, and proposes clinical
decision support as a Hopkins extension. Faculty named as prospective fits,
prioritizing established researchers with substantive connections, are:

- **Mark Dredze:** reader-centered language-system evaluation that accounts for
  expertise and informational needs; see his
  [current profile](https://www.cs.jhu.edu/~mdredze/) and
  [Information Satisfaction paper listing](https://www.cs.jhu.edu/~mdredze/publications/).
- **Suchi Saria:** reliable clinical AI and human-machine teaming; see her
  [Malone Center profile and affiliations](https://malonecenter.jhu.edu/people/suchi-saria/)
  and [medical decision-making project](https://malonecenter.jhu.edu/projects/human-machine-teaming-for-medical-decision-making/).
- **Benjamin Van Durme:** information-seeking agents and verifiable language
  generation for evidence-grounded assistance; see his
  [research overview](https://www.cs.jhu.edu/~vandurme/research.html).

These are proposed research connections, not confirmed mentoring arrangements.
The drafts preserve the distinction between the ILIV-SHAP human experiment
and ComplLLM evaluations, and between checklist consistency against reference
judgments and objective scientific quality. The cover letter's date is fixed
at November 15, 2026; update it before submission. Degree completion remains
“expected in 2027,” as in the existing letter.

Compile and refresh the delivery copies from the repository root:

```sh
latexmk -xelatex -outdir=output/build/jhu research-statement.tex
latexmk -xelatex -outdir=output/build/cover-letters -jobname=jhu -usepretex='\def\Program{jhu}' cover-letter.tex
cp output/build/jhu/research-statement.pdf output/pdf/ziyang-guo-jhu-research-statement.pdf
cp output/build/cover-letters/jhu.pdf output/pdf/ziyang-guo-jhu-cover-letter.pdf
```

## Princeton CITP cover letter (December 2026)

The CITP letter body is `cover-letters/body/citp.tex`; select `citp` in
`cover-letter.tex`. Its date is `\today`. Its first two paragraphs
are the source of `cover-letters/shared.tex`.

The [CITP Fellows Program page](https://citp.princeton.edu/programs/fellows-program)
and [Interfolio posting](https://apply.interfolio.com/194712), checked on
December 3, 2026, request a CV, research statement, cover letter, and three
references, with no formatting requirements. Full consideration requires
submission by **December 7, 2026, 11:59 p.m. EST**; the start date is
September 1, 2027. Advisers named in the letter (Arvind Narayanan, Manoel
Horta Ribeiro, Molly Crockett) are all listed as hiring for 2027-28; these are
proposed connections, not confirmed mentoring arrangements.

```sh
latexmk -xelatex -outdir=output/build/cover-letters -jobname=citp -usepretex='\def\Program{citp}' cover-letter.tex
cp output/build/cover-letters/citp.pdf output/pdf/ziyang-guo-citp-cover-letter.pdf
```

## UChicago DSI Scholars application version (November 2026)

Set `\jhuversionfalse` and `\dsiversiontrue` in `research-statement.tex`
to compile the DSI version. It inputs introduction, current work, future work,
and UChicago fit from `tex/dsi-3-page-version/`; the separate scientific-review
section remains commented out. The original files in `tex/2-page-version/`
remain unchanged; set both version switches to false to compile them.

The [DSI Scholars requirements and FAQ](https://datascience.uchicago.edu/research/postdoctoral-programs/dsi-scholars/)
allow three pages of research narrative **excluding references**. This version
places the bibliography on a separate page. It develops the LLM-review audit
and [learned-checklist application](https://arxiv.org/abs/2610.28666), then proposes
benchmarks and complementary agents for scientific judgment. The ongoing audit
is distinguished from the checklist paper's correlated-agreement objective;
simulation and human-study results retain their respective reference targets.

The fit paragraph names Chenhao Tan and James Evans as prospective mentors and
connects [Novel Intelligence](https://datascience.uchicago.edu/research/novel-intelligence/)
with [AI+Science](https://datascience.uchicago.edu/research/ai-science/).
Faculty connections are grounded in
[Tan's research](https://computerscience.uchicago.edu/people/chenhao-tan/),
[AI-assisted scientific verification](https://datascience.uchicago.edu/insights/keeping-science-alive-a-university-of-chicago-project-is-using-ai-to-update-old-science/),
and [Evans's work on human-aware AI for discovery](https://news.uchicago.edu/story/human-aware-ai-helps-accelerate-scientific-discoveries-new-research-shows).

Compile from the repository root:

```sh
latexmk -xelatex research-statement.tex
```

The submission copy is `output/pdf/ziyang-guo-dsi-research-statement.pdf`.

## RegLab application version (October 2026)

The RegLab cover letter body is `cover-letters/body/reglab.tex`; select
`reglab` in `cover-letter.tex`. It retains the automatic `\today` date, so
recompiling re-dates it. It uses the statement's `researchstatement` class
and body font, with a Northwestern Computer Science letterhead adapted from
[Fumeng Yang's reference letter](https://www.fmyang.com/files/statements/GENERIC-letter_2023.pdf).
The vector wordmark in `pic/northwestern-cs-letterhead.pdf` was extracted from
that reference; the institutional address, recipient, date, and contact footer
are editable LaTeX in `cover-letters/format.tex` and the body file. The current revision fits on one page
with 11-point body text. Compile with XeLaTeX.
The compiled application PDF is
`output/pdf/ziyang-guo-reglab-cover-letter.pdf`. Compile from the repository root:

```sh
latexmk -xelatex -outdir=output/build/cover-letters -jobname=reglab -usepretex='\def\Program{reglab}' cover-letter.tex
cp output/build/cover-letters/reglab.pdf output/pdf/ziyang-guo-reglab-cover-letter.pdf
```

The cover letter addresses the [RegLab posting](https://hai.stanford.edu/research/fellowship-programs#reglab)'s
research, methods, fit, and professional-goals requirements. The current draft
preserves the author's revised focus on creative tasks, tacit expertise, and
collaboration with agency partners. Expected PhD completion is 2027,
as listed in the [September 2026 CV](https://ziyangguo.com/assets/pdf/ziyang_guo_CV.pdf).

Verified updates also applied to the original statement and bibliography:

- [ComplLLM](https://www.hullmanlab.northwestern.edu/paper/2026/10/04/complllm.html)
  is accepted at NeurIPS 2026. Its bibliography entry now names the main-conference
  venue and uses Kenneth Holstein's full name.
- The [ICLR 2026 paper](https://www.hullmanlab.northwestern.edu/paper/2026/01/01/aciv.html)
  is now titled *Explaining and Improving Information Complementarities in
  Multi-Agent Decision-making*. Unverified volume and page fields were removed.
- Human-study wording now identifies the preregistered 421-participant house-price
  experiment from the [ICLR paper](https://ziyangguo.com/assets/pdf/ICLR2026_informative_analysis.pdf).
  The [public ComplLLM preprint](https://arxiv.org/html/2602.19458v1) supports the
  listed application domains but does not establish the original blanket claim
  of preregistered human improvements across those domains. The wording therefore
  distinguishes those evaluations from the verified human experiment.

## Original template documentation

![Preview](preview.png)

This is the format I created for my faculty job applications in the 2023--24 cycle. You can view my research statement at this [link](https://www.fmyang.com/files/statements/Fumeng_Yang-RS_2023.pdf). Several people asked me for this template. I'm happy to share it, although I think this template is a little hard to use. :-) It works best if you need lots of figures. The main file is `template-RS.tex`, and most of the formatting is in `researchstatement.cls`.

**2024/12/23 update**: This template is unexpectedly getting a bit of attention. I converted `format.tex` into a `.cls` file and also fixed the figure caption font problems.

**2026/01/09 update**: Getting a bit bored in Key Largo. I made minor changes to "Please read!" and font size, and used Cursor to standardize the `.cls` file.

## Basics

You need to use XeLaTeX to compile this document. On Overleaf, Menu → Compiler. You should change the name (First Last) in the `template-RS.tex` file.

The colors are specified in the `researchstatement.cls` file, around line 92. The convention is to match your home school color.

The figure on the right is specified using `minipage`. The drawback is that you have to end the text at the same position as the figure. If the text is too long, the text column will overflow and the whole page will be pushed to the next page. So you have to end the text at the right point, or move the extra part to the next page manually. Sometimes `\vspace` gives you a bit of extra room. Sorry, I don't know how to make this more flexible. You may need to use lots of `\vspace`. P.S. using `wrapfigure` will be more painful.

## Advanced

**Font** The fonts I used for my applications are slightly different. I changed them because one of them is a commercial font, and because I want to preserve a bit of uniqueness :-). I chose different fonts, but I also think these fonts are decent. You can change them by loading different TTF files in the `researchstatement.cls` file. I suggest using a font that matches your CV. So if you use a serif font in your CV, you should at least use a serif font here. I chose to use the identical fonts—Your materials will be reviewed together.

**Spacing and Size** You can change line spacing (`\linespread`, around line 185), section title size, page margin, paragraph spacing (`\parskip`) etc. in the `researchstatement.cls` file. You can change the font size in the main file.
