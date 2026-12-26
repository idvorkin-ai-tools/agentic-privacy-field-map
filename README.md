# Agentic privacy, mapped

A field map of *Open and Emergent Problems in Agentic Privacy and Security: A Contextual Angle*
(Bagdasarian, Tsai et al., 2026), the report of the Google Contextual Agent Privacy and Security
(CAPS) Workshop, New York City, November 2025.

- Source PDF: https://storage.googleapis.com/gweb-research2023-media/pubtools/1047874.pdf
- Publication page: https://research.google/pubs/open-and-emergent-problems-in-agentic-privacy-and-security-a-contextual-angle/

**Live: https://idvorkin-ai-tools.github.io/agentic-privacy-field-map/**

Twenty-eight pages plus a spine:

- **The lens** (`concepts/`): Contextual Integrity applied to agents; the three challenge
  dimensions and the four threat models.
- **The open problems** (`problems/`): one page per problem area, §5 through §12, covering all 51
  numbered open problems. Each problem has an anchor, e.g. `problems/model-reasoning.html#op-8-3`.
- **The memory case** (`guide/bridge.html`, then `memory/`): the CIMemories benchmark (FAIR at Meta,
  [arXiv:2511.14937](https://arxiv.org/abs/2511.14937), ICLR 2026), what it found and where it sits
  in the report's framework. Until December 2026 it was a site of its own,
  [cimemories-field-map](https://github.com/idvorkin-ai-tools/cimemories-field-map), whose old
  addresses now point here.
- **Explore** (`explore/`): `leak-paths.html`, a data-flow graph of one agent with seven leak paths;
  `flow-explorer.html`, one information flow with its five parameters as controls;
  `composition-explorer.html`, how a small leak rate per message adds up.
- **Guides** (`guide/`): read it in 10 minutes, for builders (twelve practices and seven memory
  lessons), glossary.

`memory.css` holds the rules only the memory pages use. `lab/` is the maths behind the widgets,
checked against the pages by `node --test tools/tests/`. `data/pairs.json` is a small sample of the
public [facebook/CIMemories](https://huggingface.co/datasets/facebook/CIMemories) release (synthetic
people; CC BY-NC 4.0), reproduced with attribution.

The index and the 10-minute guide carry the report's five reasoning steps as a spine with the
pages hung off each step. "What came next" (index, dated) and the per-page "Further reading"
lists track recent work around the report, checked against arXiv on 2026-10-26.

Original explanation, grounded in the report. Section, page and open-problem numbers are the
report's own; the report is © its authors. CIMemories is © its authors; numbers are quoted with their table or figure.
