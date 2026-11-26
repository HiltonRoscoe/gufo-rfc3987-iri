# gUFO-RFC 3987

A gUFO specification ontology. Namespace `https://hiltonroscoe.com/ns/gufo/iri#`. Turtle prefix `iri`.

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`, from `com.hiltonroscoe.gufo:gufo-coverage`. Clause and coverage individuals stay in this namespace. The spine declares `cov:clauseNumber` and does not import the vocabulary. Glossary generation, content-model automata, and infoset lowering are not part of the harness. Add them here only when this specification needs them.

## Edition

RFC 3987, January 2005, is the tracked edition (`references/rfc3987.txt`). No erratum is pinned. Normative references with a public text are pinned beside it: RFC 3986, RFC 2234, RFC 3629, RFC 3490, RFC 3491, and RFC 2119. ANSI X3.4-1986, ISO/IEC 10646:2003, Unicode 4.0.1, UAX #9 (March 2004), and UAX #15 (April 2003) have no local text.

Legacy extended IRIs, W3C Note of 3 November 2008, is pinned at `references/leiri-20081103.html` and cited. It is not a second language.

The board mark for the tracked text is free-to-copy. The archetype copyright value is `original`. The gate re-extracts each `.html`, `.htm`, `.xhtml`, `.xml`, and `.txt` file in `references/` and compares it with `ontology/extracted-manifest.txt` and `ontology/provisions.tsv`. `gufo-harness-html` is already a test dependency. A PDF edition adds `com.hiltonroscoe.gufo:gufo-harness-pdf` and is not part of that comparison.

`iri:IRI` is the identifier, an abstract individual. `uri:URI` is imported from `https://hiltonroscoe.com/ns/gufo/uri#` and is a subclass of `iri:IRI`. `iri:IriBeyondUsAscii` is an IRI that is not a URI. `iri:IriSyntax` is the grammar, a formal language, aligned with `uri:UriSyntax` and not a subclass of it. The two conversion procedures are recorded. Later specifications import this ontology and use `iri:IRI`. They do not declare a second IRI class, and they do not declare a second URI class.

## Gate

```powershell
.\ci\gate.ps1
```

The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL, the competency catalog, and a coverage entry for every leaf. `cq/foundational-cq.ttl` is the question list. A negative is an inconsistency probe or an asserted `owl:disjointWith`. A phase passes only when all of them pass. The sibling checkout `../gufo-markup` supplies the markup import. The sibling checkout `../gufo-rfc3986-uri` supplies the URI import, pinned at `e6c81c5180e49a55c62c22b25b7f448e4aabeb1f`.

Definitions in the Turtle are original wording. `iri:specQuote` is declared and unused.

When the gate fails, use `skills/ontology-inconsistency-triage/`. Fix a modeling error. Stop when the specification text does not force the reading.

## Layout

```
references/                    pinned edition and incorporated texts (PDF files are gitignored)
ontology/foundational.ttl      Phase 1 spine. Imports gUFO, markup, and the URI ontology
ontology/alignment.ttl         markup:alignsWith from the IRI grammar to the URI grammar
ontology/foundational-abox.ttl Phase 1 examples, including one URI and one IRI beyond US-ASCII
ontology/clauses.ttl           leaves 1.1, 2.1, 2.2, 3.1, and 3.2
ontology/coverage.ttl          one Coverage- entry per leaf
ontology/extracted-manifest.txt  re-extraction of references/
ontology/provisions.tsv        requirement rows from that extraction
cq/                            competency-question catalogs the gate executes
docs/clause-map.md             clause to phase map, written before any class
tests are under src/test/java
skills/ontology-inconsistency-triage/
ci/gate.ps1
```

The clause map is `docs/clause-map.md`. This phase declares `iri:IRI`, `iri:IriBeyondUsAscii`, and `iri:IriSyntax`, and no other domain class. Do not add a `gufo:Kind` of `gufo:Object`. For each construct that also exists in another ontology, record import, subclass, alignment, citation, or a shared third ontology in the module comment before the axiom. Modules of this specification import one another. Do not add classes to another specification's namespace.

Each later phase is one module, one A-box, one catalog, and one gate test. A normative production is encoded, or recorded with a rationale that names an expressivity limit.
