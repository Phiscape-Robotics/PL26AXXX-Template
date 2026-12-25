# HOW TO USE — HLDD Overleaf Template

## 1. Purpose

This is a reusable High-Level Design Document (HLDD) template for engineering
projects. The template separates the visual/document standard from the
project-specific technical content.

Every project should normally contain:

- A system block diagram
- A circuit diagram
- A pseudocode / algorithm section
- Hardware and software descriptions
- Constraints and engineering objectives
- Bill of Materials (BOM)
- Risk assessment
- Academic / engineering alignment
- References

---

## 2. Create a New Project

Do not edit the master template directly.

### In Overleaf

1. Create a new blank Overleaf project.
2. Upload the contents of this template folder.
3. Keep the same folder structure.
4. Open `main.tex`.
5. Compile once before making changes.
6. Then customize `config.tex` and the section files.

---

## 3. Folder Structure

```text
overleaf_hldd_template/
│
├── main.tex
├── config.tex
├── project_exp.txt
├── HOW_TO_USE.md
├── README.md
│
├── sections/
│   ├── 00_titlepage.tex
│   ├── 01_document_control.tex
│   ├── 02_introduction.tex
│   ├── 03_problem_statement.tex
│   ├── 04_objectives.tex
│   ├── 05_methodology.tex
│   ├── 06_firmware.tex
│   ├── 07_bom.tex
│   └── 08_conclusion.tex
│
├── figures/
│   ├── block_diagram.png
│   ├── circuit_diagram.png
│   └── README.txt
│
└── tables/
```

---

# 4. Start with `project_exp.txt`

Before editing the formal document, explain the project in your own words in
`project_exp.txt`. It is background for preparing the project metadata and
tailoring the sections in `sections/`. Write freely, and mark assumptions or
open questions clearly so they are not presented as confirmed facts. This file
is a writing aid and is not printed in the PDF.

Use the brief to decide what belongs in `config.tex` and the section files. The
formal document still lives in those `.tex` files; the text brief provides the
project context for writing them.

# 5. Project Metadata — `config.tex`

The document's global metadata and visual configuration are in:

```text
config.tex
```

At the beginning of a project, update:

```latex
\newcommand{\DocumentTitle}{PROJECT TITLE}
\newcommand{\DocumentSubtitle}{Core Specifications \& System Blueprint}
\newcommand{\DocumentType}{HIGH LEVEL DESIGN DOCUMENT}
\newcommand{\DocumentID}{PROJECT-HLDD-2026-001}
\newcommand{\DocumentVersion}{1.0.0}
\newcommand{\ReleaseDate}{Month DD, YYYY}
\newcommand{\PreparedFor}{Final Year B.Tech Academic Project}
\newcommand{\CompiledBy}{Organization / Team Name}
\newcommand{\TargetFramework}{University / Academic Framework}
\newcommand{\HeaderTitle}{PROJECT / SYSTEM NAME}
\newcommand{\HeaderVersion}{HLDD V1.0}
\newcommand{\FooterText}{Confidential - Internal Architecture Framework}
```

These values automatically appear on the title page, header, footer, and PDF
metadata where applicable.

### Do not normally modify

The following sections of `config.tex` define the common visual standard:

- Package imports
- Color palette
- Header/footer formatting
- Section heading styles
- Code listing styles
- Hyperlink styling

Only change these if the organization wants to change the master document style.

---

# 6. Add Project Diagrams to `figures/`

Every HLDD should have two main technical figures.

## Figure 1 — System Block Diagram

Keep editable draw.io source files in `figures/`, for example
`figures/block_diagram.drawio`. LaTeX does not render `.drawio` files directly.
Export each diagram from draw.io as PDF, PNG, or JPG into the same folder, using
the expected base name. For example, export the block diagram as:

```text
figures/block_diagram.png
```

It is automatically inserted by:

```latex
\includegraphics[
    width=0.92\textwidth,
    height=0.58\textheight,
    keepaspectratio
]{figures/block_diagram}
```

### What the block diagram should show

Show the functional architecture:

```text
Input
  ↓
Controller / Processing
  ↓
Actuator / Output

with sensors, communication, power, UI, cloud/server,
or other major functional blocks as applicable.
```

Do not use the block diagram for detailed component-level wiring.

---

## Figure 2 — Circuit Diagram

Likewise, keep a circuit source file in `figures/` and export it as:

```text
figures/circuit_diagram.png
```

It is automatically inserted by:

```latex
\includegraphics[
    width=0.95\textwidth,
    height=0.62\textheight,
    keepaspectratio
]{figures/circuit_diagram}
```

### What the circuit diagram should show

Show the electrical implementation:

- Controllers
- Sensors
- Actuators
- Power supply
- Regulators
- Drivers
- Protection
- Connectors
- Communication interfaces
- Important component values

Make sure the diagram remains readable when printed.

---

# 7. Recommended Figure Format

For engineering diagrams, prefer:

```text
PDF > PNG > JPG
```

PDF is preferred for vector diagrams.

If using PNG:

- Use high resolution.
- Avoid screenshots where possible.
- Make labels readable.
- Avoid excessive whitespace.

If you use a different filename, update the corresponding
`\includegraphics{...}` command in:

```text
sections/05_methodology.tex
```

---

# 8. Pseudocode

Most projects should include pseudocode.

The standard location is:

```text
sections/05_methodology.tex
```

The template already includes an `algorithm2e` pseudocode environment.

Example:

```latex
\begin{algorithm}[H]
\caption{System Operating Algorithm}

Initialize system\;
Initialize sensors\;

\While{system is active}{
    Read sensor data\;
    Process data\;

    \eIf{condition is normal}{
        Generate output\;
    }{
        Trigger fault response\;
    }
}

Shutdown system safely\;

\end{algorithm}
```

### What pseudocode should describe

Pseudocode should describe the **system logic**, not reproduce the actual
programming language source code.

For example:

```text
Initialize
↓
Read sensor
↓
Validate data
↓
Process
↓
Decision
↓
Control actuator
↓
Update display
↓
Repeat
```

Use actual source code only when implementation details are specifically
required. The software design section can contain representative code when needed.

---

# 9. Section-by-Section Editing

## `sections/00_titlepage.tex`

Normally no editing is required.

It automatically uses metadata from `config.tex`.

---

## `sections/01_document_control.tex`

Fill in:

- Revision history
- Document purpose
- Target audience
- Executive abstract
- Academic / organizational alignment

The Document guide follows the executive abstract and lists top-level sections
and References. Run pdfLaTeX twice after edits to refresh the page numbers.
Repeat if LaTeX requests another pass.

---

## `sections/02_introduction.tex`

Describe:

1. Industrial Setup — the existing environment, systems, and practices
2. Identified Gap — current limitations and the engineering need

Describe the proposed innovation and gap-closing approach under System
Architecture in `sections/05_methodology.tex`.

---

## `sections/03_problem_statement.tex`

Define:

- Formal problem statement
- Engineering constraints
- Physical constraints
- Electrical constraints
- Computational constraints
- Cost constraints
- Environmental constraints
- Regulatory/interface constraints
- Operational targets

Do not add arbitrary constraints. Use values that have been established for
the actual project.

---

## `sections/04_objectives.tex`

Define the engineering objectives.

Objectives should be measurable where possible.

Example:

```text
Design a system capable of measuring X within Y accuracy.
```

is preferable to:

```text
Design a highly accurate system.
```

---

## `sections/05_methodology.tex`

This is the main technical section.

The standard order is:

```text
5.1 System Architecture
    → Exported block diagram from `figures/`

5.2 Hardware / Circuit Design
    → Exported circuit diagram from `figures/`

5.3 Subsystem Configuration
    → Individual subsystem descriptions

5.4 Software / Control Logic
    → Software architecture

5.5 Pseudocode / Algorithm
    → Main system algorithm

5.6 Operating Sequence
    → Normal operation
```

The two main diagrams should not be removed unless the project genuinely does
not contain the corresponding engineering artifact.

---

## `sections/06_firmware.tex`

Use this for:

- Software modules and responsibilities
- Data flow and communication
- Fault handling and recovery

Methodology explains how the system operates; this section explains how the
software is organized to support that operation. Reference the methodology's
algorithm and the system failure recovery protocol rather than repeating them.
Use the illustrative code structure as a guide to the expected level of detail.
Replace it with representative project-specific code in the appropriate language,
adapting the structure to the actual design. Do not duplicate the complete source
code of the project unless required.

---

## `sections/07_bom.tex`

Add the complete prototype BOM.

Recommended columns:

```text
Item
Component Name
Specification
Quantity
Unit Cost
Total Cost
```

Update the cumulative budget.

---

---

## `sections/08_conclusion.tex`

Include:

- Academic / framework alignment
- Engineering outcomes
- Ethical and safety considerations
- Final design summary
- Future development

---

# 10. Adding References

References are maintained at the end of:

```text
main.tex
```

Example:

```latex
\begin{thebibliography}{99}

\bibitem{reference1}
Author,
\emph{Title},
Publisher/Journal, Year.

\end{thebibliography}
```

Cite them in the document using:

```latex
\cite{reference1}
```

For a larger project, this template can later be converted to a `.bib` /
BibTeX-based reference system.

---

# 11. Recommended Workflow

Use this order when preparing a new HLDD:

```text
1. Explain the project in project_exp.txt
       ↓
2. Update config.tex
       ↓
3. Prepare block diagram
       ↓
4. Prepare circuit diagram
       ↓
5. Write problem statement
       ↓
6. Define objectives
       ↓
7. Describe architecture
       ↓
8. Describe hardware
       ↓
9. Describe software/control logic
       ↓
10. Write pseudocode
       ↓
11. Prepare BOM
       ↓
12. Complete project-specific technical and academic alignment sections
       ↓
13. Record project risks and mitigations in relevant sections
       ↓
14. Add references
       ↓
15. Compile and check PDF
       ↓
16. Final technical review
```

---

# 12. Final Review Checklist

Before submitting an HLDD, verify:

### Document
- [ ] Project title is correct
- [ ] Document ID is correct
- [ ] Version is correct
- [ ] Date is correct
- [ ] Author / organization is correct
- [ ] Header/footer is correct

### Technical
- [ ] Block diagram included
- [ ] Circuit diagram included
- [ ] Subsystems described
- [ ] Inputs and outputs identified
- [ ] Interfaces identified
- [ ] Pseudocode included
- [ ] Operating sequence explained
- [ ] Failure handling addressed

### Engineering
- [ ] Constraints have measurable values where applicable
- [ ] BOM is complete
- [ ] Costs are calculated
- [ ] Timeline is realistic
- [ ] Risks and mitigations are documented

### Presentation
- [ ] Figures are readable
- [ ] Tables fit the page
- [ ] No placeholder text remains
- [ ] Captions are present
- [ ] Figure references are correct
- [ ] No blank pages
- [ ] No compilation warnings affecting the document

---

# 13. Master Template Principle

The template should remain visually consistent across projects.

Project-specific changes should normally be limited to:

```text
config.tex
sections/*.tex
figures/*
tables/*
references
```

Do not change the global visual style for individual projects unless there is
a specific requirement.

This ensures that all HLDD documents produced by the organization have a
consistent professional appearance.

## 14. If the diagram exports are not ready yet

The template compiles when diagram exports have not been added. A figure is
included only when an exported image with one of these names exists:

```text
figures/block_diagram.pdf
figures/block_diagram.png
figures/block_diagram.jpg

figures/circuit_diagram.pdf
figures/circuit_diagram.png
figures/circuit_diagram.jpg
```

You can start writing before the diagrams are finalized. Keep `.drawio` source
files in `figures/`; export them to a supported format above when you want them
to appear in the PDF.
