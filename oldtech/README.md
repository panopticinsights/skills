# oldtech

**Find engineering solutions in Russian-language technical magazines and turn them into testable design ideas.**

`oldtech` is a research skill for AI agents. Give it a practical problem, a physical principle, or the name of a device. It searches historical publications, explains how the designs work, and shows which details still need verification. Engineers, makers, educators, and product teams can use it to compare mechanisms or explore a new use for an existing design.

## Try it

In an agent that has the skill installed, ask a question like this one.

> Use $oldtech to find a way to ventilate a greenhouse without electricity. Explain the mechanism, cite the original article, draw a functional diagram, and propose a test against a manually operated vent. Answer in English.

The skill responds in Russian by default. You can request another language and keep the original Russian article titles for easier lookup.

## Worked example · A passive greenhouse vent

In [«Теплица-автомат» by К. Соломенцев](https://modelist-konstruktor.com/vse-dlya-dachi/teplica-avtomat), the author describes a greenhouse window that opens as the air warms. The publisher dates the web page 23 February 2024. The original print issue is unconfirmed.

| Finding | Details |
| --- | --- |
| Published mechanism | Air expands inside a partly filled vessel and pushes water into a second container. The added weight tips the pivoting window open. |
| Engineering interpretation | The mechanism converts temperature changes into a shift in balance. The window’s mass distribution affects whether it opens. |
| Proposed adaptation | Add an adjustable counterweight so the same assembly can be evaluated on different windows. |
| Proposed test | Compare opening temperature, response time, and time above the target temperature against a manually operated vent under comparable conditions. |

The simplified diagram shows the opening sequence. It omits dimensions and assembly details.

```mermaid
flowchart TD
    A["Air in the vessel warms"] --> B["Air expands and displaces water"]
    B --> C["The receiving container gets heavier"]
    C --> D["The balance shifts"]
    D --> E["The vent opens"]
```

## Eleven capabilities

| # | Capability | What you get |
| --- | --- | --- |
| 1 | Search by problem | A shortlist of ways to perform a function within your constraints. |
| 2 | Search by principle | Related designs that use the same physical effect, including examples filed under older terminology. |
| 3 | Find products and prototypes | An evidence-based distinction between commercial products, prototypes, workshop builds, concepts, and designs of unknown status. |
| 4 | Classify findings | A catalog organized by industry, function, physical principle, design type, complexity, and development stage. |
| 5 | Analyze a design | A description of its purpose, inputs, outputs, parts, operating sequence, limits, and missing specifications. |
| 6 | Draw diagrams | Functional, structural, kinematic, hydraulic, pneumatic, or electrical diagrams at the level of detail the source supports. |
| 7 | Compare alternatives | A comparison of performance, energy use, parts, repairability, and evidence quality under stated conditions. |
| 8 | Modernize a design | Proposed substitutions for materials, components, or controls, with compatibility checks against current documentation. |
| 9 | Explore other industries | New applications for a mechanism, with the operating conditions and failure modes that could limit transfer. |
| 10 | Plan an experiment | A hypothesis, baseline, measurements, success criteria, and stopping conditions for a small test. |
| 11 | Maintain a catalog | Updated records with stable IDs, source links, related variants, and a summary of changes. |

## Sources and coverage

The [source guide](references/sources.md) lists 11 entries for Russian-language periodicals and collections. The original names help readers locate issues and verify citations.

| Research interest | Starting points |
| --- | --- |
| Inventions, industrial technology, applied science | Юный техник · Техника — молодёжи · Наука и жизнь |
| Mechanisms, models, workshop projects | Моделист-конструктор · ЮТ для умелых рук · Левша · Конструктор |
| Electronics, sensors, control systems | Радио |
| Educational projects and demonstrations | Горизонты техники для детей · Мастерок |
| Tools, furniture, repairs | САМ |

The guide groups «САМ» and «Сам себе мастер» in one entry. Check the masthead and cite each publication by its own title.

Coverage depends on archive access, scan quality, and the tools available to the agent. The package contains research instructions and reference guides. It does not include a complete magazine collection or a prebuilt database of inventions.

## How to read a result

- **Source access** — A table of contents provides a lead. An article or a readable figure can support a description of the mechanism.
- **Evidence** — An author’s claim, a calculation, a reported measurement, and an independent test carry different weight. Missing values stay unknown.
- **Diagrams** — A functional diagram explains the principle. A detailed schematic requires legible source drawings and verified connections.
- **New applications** — Modern adaptations and experiments are labeled as proposals. An archive search cannot establish patentability or freedom to operate.

Each record can include the publication, author, issue, printed page, figure number, and URL. A PDF page index is recorded separately. Catalogs can be delivered as Markdown, CSV, XLSX, or JSON, depending on the task and available tools.

## Use the skill in your project

Place the `oldtech` directory in your agent’s skills location, preserving the layout below. Follow your host’s instructions to enable local skills. For archive research, provide web access or readable copies of the relevant issues. OCR can help locate passages in scans.

| File | Purpose |
| --- | --- |
| [SKILL.md](SKILL.md) | Main instructions and research workflow |
| [references/sources.md](references/sources.md) | Archive links, historical search terms, and access notes |
| [references/catalog.md](references/catalog.md) | Record fields, classification, and duplicate handling |
| [references/engineering.md](references/engineering.md) | Diagram conventions, modernization checks, and experiments |
| [agents/openai.yaml](agents/openai.yaml) | Display name, short description, and default prompt |

## More example prompts

> Use $oldtech to search for hydraulic ram pumps under the terms «гидротаран», «таранный насос», and «водяной таран». Compare the reported supply head and delivery height. Flag missing measurements.

> Use $oldtech to find workshop jigs that improve repeatability. Identify one mechanism that could transfer to furniture assembly and suggest a test for alignment error.

> Use $oldtech to add these articles to my CSV catalog. Keep existing IDs, link reprints to the original records, and list uncertain duplicates for review.
