# A Physics-Grounded 3D Visualizer of How Histone Modifications Regulate Gene Transcription Through DNA Accessibility

**Elif Su Gökbayrak and Mila Atalay**

An interactive 3D teaching tool that shows how histone modifications change chromatin packing, DNA accessibility, and gene transcription.

## What it does

- Shows a 3D chromatin fiber of 12 nucleosomes, with DNA wrapped around histone cores and H3 and H4 tails.
- Lets users add or remove four histone modifications on the gene's promoter:
  - **H4K16ac** removes a positive charge, so the chromatin fiber unfolds.
  - **H3K27ac** attracts the SWI/SNF remodeler, which slides a nucleosome off the transcription factor binding site.
  - **H3K4me3** helps RNA polymerase II start, through TFIID.
  - **H3K9me3** lets HP1 bind and pack the chromatin, silencing the gene.
- Displays live readouts of packing, DNA accessibility, transcription factor binding, RNA polymerase II recruitment, and mRNA output.
- After each step, a "What could be observed?" panel shows a before/after table, where to look on the model, and a conclusion.

## The physics model

Chromatin packing is calculated from screened electrostatics (Debye–Hückel) and Boltzmann statistics, using a nucleosome–nucleosome attraction of about 9 k<sub>B</sub>T from published coarse-grained simulations. DNA breathing, transcription factor binding (a binding equilibrium), and RNA polymerase II recruitment are modeled from experimental literature. All equations are shown live inside the tool.

This is a teaching model, not a quantitative prediction. Its assumptions and limits are listed in the tool.

## How to use

Open `index.html` in any web browser. Nothing needs to be installed.

Or visit the live version: *(add your GitHub Pages link here)*

## Main sources

- Shogren-Knaak et al. (2006), *Science*: H4K16ac and chromatin folding
- Chatterjee et al. (2011), *Nucleic Acids Research*: H3 acetylation and SWI/SNF
- Hiragami-Hamada et al. (2016), *Nature Communications*: HP1 bridging of H3K9me3
- Vermeulen et al. (2007), *Cell*: TFIID reads H3K4me3
- Lin et al. (2024), *eLife*: nucleosome–nucleosome interaction energy
- Polach & Widom (1995), *J. Mol. Biol.*: DNA breathing

The full list, with what each source is used for, is in the "Sources" tab of the tool.

## Acknowledgments

The simulation code was developed with AI assistance (Claude, by Anthropic). The research question, scientific content, and testing are the authors' own work.
