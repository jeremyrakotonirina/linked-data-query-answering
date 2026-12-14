# Query Answering over Linked Data

**Semantic Web methods, auditable LLM hybridization, and OWL 2 DL reasoning.**

> M1 Data, Knowledge & Hybrid Artificial Intelligence · *Foundations of Knowledge Graphs* (Prof. Yue Ma) · Université Paris-Saclay
> Authors: **Jeremy Rakotonirina**, **Naïm Courbois**

---

## Overview

This project shows how Linked Data answers questions that a large language model (LLM) alone answers unreliably, and how the two can be combined in a verifiable way.

| Part | Question | Approach | Result |
|---|---|---|---|
| **Q1** | *Who is the French archer who won an Olympic event and received the Legion of Honour?* | Multi-criteria SPARQL on **Wikidata** and **DBpedia** | **Sébastien Flute** (`wd:Q1311057`), gold at Barcelona 1992, Knight of the Legion of Honour |
| **Q2** | *Which celestial bodies were visited by space probes that analysed their chemical or atmospheric composition, and which elements were identified?* | Schema discovery + structured SPARQL, compared with an LLM-only baseline | Mars: 13 probes, 4 substances (CO₂, Ar, N₂, O₂). Reveals a **causality gap**: the graph never says *which probe detected which substance* |
| **Q3** | *Explain the answers* | `CONSTRUCT` justification subgraph (35 triples) loaded into **Apache Jena Fuseki**, then a bounded **LLM audit** | LLM output split into *KG-verified facts* and *external context*, with no hallucinated KG facts |
| **Bonus** | *Before vs. after an ontology* | Our own **OWL 2 DL ontology** (`space.owl`) built in **Protégé**, reasoned with **HermiT** | Property chains infer the missing *probe → element* link |

## Highlights

**Q1: Wikidata vs DBpedia**
- `subclass of` (P279) returns nothing for the Legion of Honour and the Olympic medal: they are linked by `part of` (P361), so the query uses the path `wdt:P361*`.
- The 1992 gold medal is not a direct award: it is a **qualifier** on the participation statement (`p:P1344 / ps:P1344 / pq:P166`).
- DBpedia's infobox has no award field, so the answer comes from Wikipedia categories (`dct:subject`). Pitfalls: the British spelling *Honour*, and a Virtuoso timeout fixed by anchoring on `dbc:French_male_archers`.
- LLMs proposed **wrong Wikidata IDs** (a rower, an actor…). Every identifier was checked by hand.

**Q2–Q3: the causality gap and the hybrid audit**
- Wikidata links *probe → body* and *body → substance* separately, but no triple says *instrument X on probe Y measured substance Z*.
- Diagnostic queries explain missing bodies: Huygens is typed as a *lander*, not a *space probe*. No probe orbits Ganymede (only Jupiter flybys).
- The `CONSTRUCT` subgraph is frozen in Fuseki and given to the LLM as a **closed base of evidence**. Any claim outside it is labelled as external knowledge.

**Bonus: `space.owl` ontology**
- Classes: `CelestialBody` (Planet, NaturalSatellite, Asteroid, Comet), `SpaceProbe` (Orbiter, Lander, Rover), `Instrument`, `Detection` (reified n-ary measurement), `ChemicalElement`.
- Defined classes: `AnalysedCelestialBody`, `ChemicalAnalysisProbe`.
- Four **OWL 2 property chains**, e.g. `performed ∘ identifies ⊑ detectedElement`, infer which probe detected which element.
- Individuals: Mars (Curiosity/SAM, Viking 1/GCMS), Titan (Huygens/GCMS), Ganymede (Galileo/NIMS), Eros (NEAR Shoemaker/XRS), 67P (Rosetta/ROSINA), plus Toutatis (Chang'e 2) as a negative control.

## Repository contents

| File | Description |
|---|---|
| `Project1_Report.pdf` | Full report: method, all SPARQL queries, results, difficulties, limitations |
| `presentation_KG.pdf` | Presentation slides |
| `space.owl` | OWL 2 DL ontology (RDF/XML), to open in Protégé |

## Reproducing the results

**SPARQL queries (Q1–Q3).** All queries are in the report. Run them on:
- Wikidata: <https://query.wikidata.org/>
- DBpedia: <https://dbpedia.org/sparql>

**Justification subgraph (Q3).** Export the `CONSTRUCT` result as Turtle and load it into an [Apache Jena Fuseki](https://jena.apache.org/documentation/fuseki2/) dataset.

**Ontology (Bonus).**
1. Open `space.owl` in [Protégé](https://protege.stanford.edu/).
2. Start the **HermiT** reasoner (*Reasoner → HermiT → Start reasoner*).
3. In the **DL Query** tab, tick *Instances* and try:
   ```
   AnalysedCelestialBody
   ChemicalAnalysisProbe
   SpaceProbe and (detectedElement value Argon)
   CelestialBody and (containsElement value Nitrogen)
   ```
4. In the *Individuals* tab, inferred assertions appear on a yellow background (e.g. `Curiosity analysed Mars`).

## Tech stack

SPARQL 1.1 · RDF · Wikidata · DBpedia · Apache Jena Fuseki · OWL 2 DL · Protégé · HermiT · LLMs (Gemini, ChatGPT)

## Limitations

- Knowledge graphs only return what is explicitly stated, and their coverage is uneven (Mars vs Ganymede).
- External context from the LLM is labelled but not proven by the graph.
- The ontology's inferences are only as good as the small, hand-built set of detections.
- The ontology models pure chemical elements, not compounds (CO₂, CH₄).

## Use of AI

An AI assistant was used to format the report in LaTeX, organise its structure and rephrase some parts. Every Wikidata identifier was checked by hand.
