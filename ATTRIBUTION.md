# Attribution -- the sample drawings of the Windows installer

WeDX Ontology Studio for Windows ships four samples, one per drawing kind, so that a first run needs no drawing of
your own (PRP-0020):

| Sample | File in the installed program | What |
|---|---|---|
| `pid-xml` | `toolkit/tests/fixtures/xml-1.3/C01V04-VER.EX01.xml` | drawing C01 "DEXPI Reference P&ID" of the DEXPI training test cases, unchanged |
| `pid-xml` | `toolkit/tests/fixtures/xml-1.3/C02V03-VER.EX02.xml` | drawing C02 of the DEXPI training test cases, unchanged |
| `pfd-xml` | `toolkit/tests/fixtures/xml-2.0.1/reference_pfd.xml` | our own generic reference PFD (no real plant), licensed with the toolkit |
| `pid-pdf` | `toolkit/tests/fixtures/pdf/reference_pid_2.0.1.pdf` | wedx-ontology's PDF rendering of the reference P&ID of the DEXPI Specification 2.0.1 |
| `pfd-pdf` | `toolkit/tests/fixtures/pdf/reference_pfd_2.0.1.pdf` | wedx-ontology's PDF rendering of our own reference PFD |

The DEXPI training test cases (C01, C02):

- Copyright: the DEXPI initiative and the contributors named in the files
- Source: https://gitlab.com/dexpi/TrainingTestCases, folder `dexpi 1.3/example pids`, commit
  `a23d61e2e089eb2ca464cd552f9ae580a2785963`
- License: Creative Commons Attribution 4.0 International (CC BY 4.0), https://creativecommons.org/licenses/by/4.0/
- Changes: none to the XML files.

The reference P&ID of the DEXPI Specification 2.0.1 (the drawing C01 in DEXPI XML 2.0.1):

- Title: DEXPI Specification 2.0.1, reference P&ID (`reference_pid.xml`)
- Copyright: DEXPI e.V.
- Source: https://gitlab.com/dexpi/Specification, tag `V2.0.1`, `src/documentation/_static/reference_pid.xml`
- License: Creative Commons Attribution 4.0 International (CC BY 4.0), https://creativecommons.org/licenses/by/4.0/
- Changes: the drawing was rendered to a vector PDF by wedx-ontology (`reference_pid_2.0.1.pdf`).

DEXPI e.V. and the contributors of the DEXPI training test cases do not endorse the Studio or the toolkit. DEXPI is a
name of DEXPI e.V. WeDX is not affiliated with or endorsed by DEXPI e.V.
The license of the Studio and the toolkit is in `LICENSE` (PolyForm Noncommercial 1.0.0) and `LICENSE-COMMERCIAL.md`;
other third-party components are in `third-party-notices.txt`.

---

# 帰属表示 -- Windows インストーラーのサンプル図面

自分の図面がなくても最初の実行ができるよう、図面の種類ごとにサンプルを 4 つ入れています（`pid-xml`、`pfd-xml`、
`pid-pdf`、`pfd-pdf`）。

- C01 と C02（`pid-xml`）は DEXPI training test cases の図面です。著作権は DEXPI イニシアチブとファイルに記載の貢献者に
  あり、Creative Commons 表示 4.0 国際（CC BY 4.0）で提供されています。XML は変更していません。
- `reference_pid_2.0.1.pdf`（`pid-pdf`）は、DEXPI Specification 2.0.1 の参照 P&ID を元にしています。
  著作権は DEXPI e.V. にあり、CC BY 4.0 で提供されています。変更点：wedx-ontology で PDF に描きました。
- `reference_pfd.xml` と `reference_pfd_2.0.1.pdf`（`pfd-xml`、`pfd-pdf`）は、自社で作った架空の PFD です。

DEXPI e.V. と training test cases の貢献者は、Studio とツールキットを推奨・保証するものではありません。
