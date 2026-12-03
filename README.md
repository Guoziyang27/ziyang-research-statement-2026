# template-research-statement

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

Both cover letters use `cover-letter.tex`, with a single independent switch:
`\jhuversiontrue` selects JHU (the default), and `\jhuversionfalse` selects
RegLab. This switches the PDF title, date, recipient, and body while sharing
the Northwestern letterhead, typography, and contact footer. The body files
remain `tex/jhu-cover-letter.tex` and `tex/reglab-cover-letter.tex`.
The research statement and cover letter switches are set separately.
The existing UChicago narrative and both cover-letter bodies are unchanged.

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
latexmk -xelatex -outdir=output/build/jhu cover-letter.tex
cp output/build/jhu/research-statement.pdf output/pdf/ziyang-guo-jhu-research-statement.pdf
cp output/build/jhu/cover-letter.pdf output/pdf/ziyang-guo-jhu-cover-letter.pdf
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

The RegLab cover letter is in `tex/reglab-cover-letter.tex`. Set
`\jhuversionfalse` in the shared `cover-letter.tex` entry point to select it.
It retains the automatic `\today` date. It uses the statement's `researchstatement` class
and body font, with a Northwestern Computer Science letterhead adapted from
[Fumeng Yang's reference letter](https://www.fmyang.com/files/statements/GENERIC-letter_2023.pdf).
The vector wordmark in `pic/northwestern-cs-letterhead.pdf` was extracted from
that reference; the institutional address, recipient, date, and contact footer
are editable LaTeX in the entry-point file. The current revision fits on one page
with 11-point body text. Compile with XeLaTeX.
The compiled application PDF is
`output/pdf/ziyang-guo-reglab-cover-letter.pdf`. Compile from the repository root:

```sh
latexmk -xelatex -outdir=output/build/reglab cover-letter.tex
cp output/build/reglab/cover-letter.pdf output/pdf/ziyang-guo-reglab-cover-letter.pdf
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
