<p align="center"><img src="docs/images/logo.png" width="112" alt="WeDX Ontology Studio logo"></p>

<h1 align="center">WeDX Ontology Studio</h1>

<p align="center">A process plant engineering ontology designed with reference to the DEXPI data model.</p>

<p align="center">
  <a href="https://github.com/motojinc25/wedx-ontology-studio/releases/latest"><b>Download for Windows</b></a> &middot;
  <a href="README.ja.md">日本語</a> &middot;
  <a href="#license">License</a> &middot;
  <a href="https://wedx.cc/solutions/ontology-studio/">Product page</a>
</p>

WeDX Ontology Studio turns plant drawings -- P&IDs and PFDs as PDF (vector, scanned or mixed) or in the standard XML
exchange format (versions 1.3, 1.4, 2.0 and 2.0.1) -- into the **WeDX Process Plant Ontology**: an OWL and SHACL
schema and TriG instances of each drawing, re-rendered SVG and PDF drawings, a 2.5D plant view and HAZOP nodes. One
Windows application holds the whole flow, and everything runs on your PC: no network connection, no account.

> **This repository holds the license, the terms and the releases of the Windows application. It holds no source
> code.** Current version: **0.30.0** (preview).

![The Drawing pane: the input PDF and the re-rendered drawing side by side, with HAZOP nodes](docs/images/drawing.png)

## What it does

- **Drawing** -- the input PDF and the re-rendered drawing side by side, overlaid or as a difference; click an object
  to select it everywhere.
- **Plant view** -- a 2.5D view of the plant: equipment shapes, piping and signal lines, a trace up or down the flow,
  search by tag.
- **Ontology** -- the run's RDF as a knowledge graph and as code (instances, core schema, SHACL shapes), with the SHACL
  results marked.
- **HAZOP nodes** -- define the nodes of a study on the drawing, see each member's state and the coverage of a run, and
  export the nodes for a HAZOP worksheet.
- **Improve** -- accept schema suggestions and digitization candidates, then run again.
- Japanese and English user interface. Four sample drawings are included, so a first run needs no drawing of your own.

![The Plant view with a downstream trace from tank T4750](docs/images/plant-view.png)

![The Ontology pane: the knowledge graph around T4750](docs/images/ontology.png)

## Download and install

1. Open the [latest release](https://github.com/motojinc25/wedx-ontology-studio/releases/latest) and download
   `WeDXOntologyStudio-0.30.0-win-amd64-setup.exe` and its `.sha256` file.
2. Optional: check the file. In PowerShell, `(Get-FileHash .\WeDXOntologyStudio-0.30.0-win-amd64-setup.exe).Hash`
   must equal the first word of the `.sha256` file, and the file's digital signature must be valid.
3. Run the installer. Its first page shows the preview terms and the license; installing means you accept them.
4. Start WeDX Ontology Studio, choose **File > New workspace** (an empty folder), open **Samples** in the Workspace
   pane, pick one and press **Run**.

Requirements: Windows 10 (version 1809 or later) or Windows 11, 64-bit (x64). The installer brings its own toolkit; Python is not needed.

## License

WeDX Ontology Studio is **source-available, not open source**. It is licensed under the
[PolyForm Noncommercial License 1.0.0](LICENSE), with a separate commercial license.

| You are | What you need |
|---|---|
| A person using it for personal study, research, experiments or hobby projects without any anticipated commercial application | Nothing more: free under PolyForm Noncommercial 1.0.0 |
| A charity, an educational institution, a public research organization, an environmental protection organization or a government institution exercising public authority | Nothing more: free under PolyForm Noncommercial 1.0.0 |
| A company of any size -- including trying or evaluating it | A commercial license |
| A person using it for an employer, a client or your own business | A commercial license |
| A public enterprise (a company or utility owned by a state or a municipality) | A commercial license |
| Building it or its outputs into a product or service | A commercial license |

This table is a summary. [LICENSE](LICENSE), [LICENSE-COMMERCIAL.md](LICENSE-COMMERCIAL.md) and [NOTICE.md](NOTICE.md)
decide, and NOTICE.md states how the Licensor reads "government institution". For a commercial license, use the
contact form at https://wedx.cc (in Japan also https://motojin.com).

The preview is provided on the terms in [TERMS.txt](TERMS.txt), which the application and the installer show before
first use.

## Notices

- Third-party components and their licenses: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md); the installed program
  also carries the full table in `third-party-notices.txt` and the license files in `licenses\`.
- The sample drawings: [ATTRIBUTION.md](ATTRIBUTION.md).
- The logo is not licensed under PolyForm; all rights reserved ([docs/images/LICENSE-LOGO.txt](docs/images/LICENSE-LOGO.txt)).
- DEXPI is a name of DEXPI e.V. WeDX is not affiliated with or endorsed by DEXPI e.V.

## Questions and reports

- A bug or a problem with the installer: open an [issue](https://github.com/motojinc25/wedx-ontology-studio/issues/new/choose). Please do not
  attach drawings you may not share.
- A security problem: see [SECURITY.md](SECURITY.md).
- A commercial license, an evaluation or anything else: the contact form at https://wedx.cc (in Japan also
  https://motojin.com).

Copyright (c) 2026 Motojin Investment, Inc. dba WeDX Digital Twins Solutions (https://wedx.cc).
