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

## Event-B

This ontology stays in OWL. No Event-B artifact is added.

The reasoned module is `https://hiltonroscoe.com/ns/gufo/iri#`. It imports gUFO, `https://hiltonroscoe.com/ns/gufo/markup#`, and `https://hiltonroscoe.com/ns/gufo/uri#`, and it declares `iri:IRI`, `iri:IriBeyondUsAscii`, and `iri:IriSyntax`. gUFO-markup has no Event-B model; its README on main records that it stays unrefined. gUFO-RFC 3986 has no Event-B model; its README on main records that RFC 3986 behavior stays in OWL because resolution and normalization change components that ontology does not declare. RFC 2234, RFC 3629, RFC 3490, RFC 3491, RFC 2119, ANSI X3.4-1986, ISO/IEC 10646:2003, Unicode 4.0.1, UAX #9 (March 2004), and UAX #15 (April 2003) are citations. `https://hiltonroscoe.com/ns/gufo/abnf#`, `https://hiltonroscoe.com/ns/gufo/utf8#`, and `https://hiltonroscoe.com/ns/gufo/uax15#` are not imported. The alignment module imports the spine and states `markup:alignsWith` from the IRI grammar to the URI grammar. It declares no class, and an alignment triple is not an import.

A machine names a class only from the closure of the module that declares the clause. Clauses 1.1, 2.1, and 2.2 are that closure: an identifier, the witness that a character outside US-ASCII is not a URI, and a grammar, present together. `uri:URI` is a subclass of `iri:IRI`. `iri:IriBeyondUsAscii` is disjoint with `uri:URI`. `iri:IriSyntax` is disjoint with `uri:UriSyntax`. Every other clause of the pinned edition has no class in this repository, so it has no closure document. The procedures in the edition change character sequences, octets, percent-encodings, and the URI components this ontology does not declare. The spine is not selected merely so that a mapped result can be named `iri:IRI` or `uri:URI`.

| Clause | Reading |
|---|---|
| 1.1 | `iri:IRI` is an abstract individual, disjoint from the grammar and from `gufo:Object`. The identifier and the resource it identifies are present together. The section points at the syntax in section 2 and the relationship in section 3. |
| 1.2 | Use in place of a URI depends on a protocol element that carries IRIs, a way to represent the repertoire, and UTF-8 for the corresponding URI. Which protocol does that is that protocol's. The mapping is section 3.1. |
| 1.3 | Character, octet, repertoire, sequence, encoding, charset, and UCS are the cited character-set terms. An IRI reference is resolved to an absolute IRI by the algorithms of RFC 3986. Those algorithms change components this ontology does not declare. A protocol element and a presentation element stay distinct. Create and generate name how an identifier comes to be used. |
| 1.4 | The document's example notation, and the RFC 2119 keyword convention. |
| 2 | An IRI is a character sequence. The same identifier may be stored as different octet sequences when the surrounding protocol uses a different encoding. The encoding is that protocol's. |
| 2.1 | The unreserved repertoire adds UCS characters beyond U+007F. `iri:IriBeyondUsAscii` is an IRI that is not a URI. Characters outside US-ASCII do not delimit components in a newly defined scheme. Component syntax is the same as in RFC 3986, and those components are not classes here. Resolution and the other RFC 3986 operations apply in the same way, and they change components the URI ontology does not declare. |
| 2.2 | `iri:IriSyntax` is the collected grammar, one formal language, aligned with `uri:UriSyntax` and disjoint from it. The productions are parts of that one rule-set. First-match-wins disambiguates co-existing alternatives. The character-level match stays outside the axioms. |
| 3 | For retrieval, the resource an IRI locates is the resource located by the URI from section 3.1. An IRI may be the presentation form of a URI protocol element. The presentation and the protocol element stay distinct individuals. |
| 3.1 | The mapping produces a URI in two steps: a UCS character sequence, then UTF-8 percent-encoding of `ucschar` and `iprivate`. The steps replace characters and octets. This ontology does not declare those sequences, and it does not import UTF-8 or UAX #15. On a URI the mapping changes nothing, and every URI is an IRI: that identity is the subclass axiom. The optional domain-name step is the cited ToASCII operation of RFC 3490; an implementation may skip it when the result matches. The listed extra ASCII characters may be percent-encoded, or the conversion fails; the edition does not choose one. The number sign, the percent sign, and the square brackets stay as written. |
| 3.2 | The conversion recovers an IRI by decoding percent-encoded octets and re-encoding octets that are not legal UTF-8 or not appropriate in an IRI. It uses UTF-8 for those steps. The result maps back to the input URI, aside from case and unreserved percent-encodings, and it may differ from any earlier IRI. The choices in the appropriateness step make the result vary. The octets are not declared, and RFC 3629 is not imported. |
| 3.2.1 | The listed references are results of the same conversion. |
| 4 | A bidirectional IRI has a logical representation and a visual one. The visual order is the cited Unicode Bidirectional Algorithm, which is not imported. |
| 4.1 | A stored or transmitted bidirectional IRI is in logical order and matches the IRI syntax, including the scheme rules. Rendering uses a left-to-right embedding, and a higher-level protocol leaves that rendering unchanged. Bidirectional formatting characters may stand before or after the IRI. The edition excludes them from the IRI. Those characters and the rendering are not classes here. |
| 4.2 | The named productions are the components the restrictions talk about, and those components are not classes. A component should not mix writing directions, and a right-to-left component should start and end with right-to-left characters. The restrictions are advice, and they do not apply to an IRI that is never displayed. A scheme may divide a component further. A component that cannot meet them may be mapped by section 3.1. |
| 4.3 | An input method produces logical order and renders by section 4.1. Updating the rendering after each character is display advice. |
| 4.4 | The examples are the same rendering. Two of them are forms the section 4.2 advice rejects. |
| 5 | Comparison asks whether two IRIs are equivalent without retrieving a resource. How much alias reduction an application performs is that application's trade-off. The material follows RFC 3986 section 6, whose normalization stays in OWL for the same reason. |
| 5.1 | Equivalence is string comparison, together with scheme rules. It does not show that two IRIs name different resources. Relative references are resolved before comparison. A comparison that selects a retrieval excludes the fragment. An application that uses IRIs only as identity tokens uses simple string comparison. Every other application selects one practice from this ladder, or from the URI ladder after the section 3.1 mapping. The edition does not choose the practice. |
| 5.2 | Comparison requires that the carrying format's escapes are already resolved. Those escapes belong to the format. |
| 5.3 | The ladder is a range of practices, ordered by cost. It is not a phase an implementation must climb. |
| 5.3.1 | Two IRIs that are the same character sequence are equivalent. That comparison does not map the IRIs to URIs. An IRI used as an identifier keeps its form in transit. The comparison uses one encoding form, and that encoding is not a class here. |
| 5.3.2 | Syntax-based normalization may treat case, percent-encoding, and dot segments as equivalent. An implementation may skip it. |
| 5.3.2.1 | Hexadecimal digits in a percent-encoding are case-insensitive, and a normalizer writes the upper case. Scheme and an ASCII host are written in lower case. Other components stay case-sensitive unless the scheme says otherwise. Case folding of non-ASCII characters, other than an IDN host, is left aside because it is culturally dependent. |
| 5.3.2.2 | Comparison assumes the IRIs are already character-normalized, and it does not normalize them itself. NFC is required when converting from a non-digital form or from a non-UCS encoding. A creator should use NFC, and may use NFKC. Both forms are the cited UAX #15, which is not imported. A third party leaves the character sequence unchanged in transit. |
| 5.3.2.3 | A normalizer decodes a percent-encoded unreserved octet. On resolution those forms locate the same resource. A local comparison may align percent-encoding, including by the section 3.1 mapping. An IRI passed onward keeps its original form. |
| 5.3.2.4 | Dot segments are removed by `remove_dot_segments` in RFC 3986, which copies a path buffer into an output buffer. The path is not a class here. |
| 5.3.3 | Scheme rules may add further equivalences: an empty path under an authority becomes `/`, and an empty or default port is removed with its colon. Empty authority and further rules belong to the scheme. The fragment is left as written. An IDN should be validated with ToASCII and character-normalized with Nameprep, and it should stay in characters rather than ACE. Those operations are RFC 3490 and RFC 3491, which are not imported. Punycode may be treated as equivalent. Other scheme rules are that scheme's. |
| 5.3.4 | A client that has observed a redirect may later treat the two IRIs as equivalent. The edition leaves that conclusion to the client. |
| 6.1 | Further limits are the component repertoire and advice against look-alike characters. Generic software leaves scheme-specific limits to the scheme. |
| 6.2 | An interface defines which character encoding it uses. The edition does not choose the encoding. The section 3.1 mapping runs when an IRI-capable component hands an identifier to a URI-only component, as late as possible, and it does not run between IRI-capable components. Those components are not classes. |
| 6.3 | In a document with a native encoding, the IRI uses that encoding. A character the encoding cannot express uses the format's escapes, or may be percent-encoded by section 3.1. When the document encoding is not UTF-8, the IRI is not placed in the document as UTF-8. The format and its escapes are not imported. |
| 6.4 | The URI corresponding to an IRI encodes original characters as UTF-8, for a scheme, one URI, or a part, as that definition says. This specification leaves scheme definitions as they are. There is no separate IRI scheme. The mapped URI satisfies the generic URI syntax and the scheme's narrower syntax. A part that does not use the IRI repertoire may use another encoding or raw octets. |
| 6.5 | A relative IRI reference is resolved by the RFC 3986 algorithms, with the additional IRI characters treated as unreserved. Those algorithms change components neither ontology declares. |
| 7 | Informative guidelines for interfaces, entry, transfer, generation, selection, display, interpretation, and upgrading. The edition fixes no single processor after-state. |
| 7.1 | An interface that carries URIs should be able to carry IRIs. Where the current interface is US-ASCII, UTF-8 is the recommended encoding. The inverse conversion of section 3.2 may be skipped. |
| 7.2 | Entry should meet the section 2.2 restrictions, by the input method, by conversion, by dropping characters, or by a warning. The edition does not choose which. An input component that talks to a URI-only component maps by section 3.1. |
| 7.3 | Heuristic detection uses the IRI syntax, and a non-ASCII character does not end the identifier. Transfer converts to the receiver's encoding, or to a URI when the receiver accepts only URIs. A clipboard transfers characters. |
| 7.4 | A generator should transform a local name into UTF-8 percent-encoding so the corresponding IRI can use the characters. The local encoding is the system's. |
| 7.5 | Publishers should avoid confusable characters. New names should generally be in NFKC. Characters in one component should be those used together in one language. These are recommendations. NFKC is the cited annex. |
| 7.6 | Where non-ASCII cannot be displayed, those parts should be percent-encoded. Bidirectional display is section 4.1. |
| 7.7 | An interpreter may accept the native encoding, the URI counterpart, legacy encodings, and extra local mappings. Which of those to accept depends on the deployment. The edition does not choose them. |
| 7.8 | The upgrade advice is to interpret before publishing, to generate after the service accepts IRIs, and to convert for display after entry software is deployed. Where the encoding is free, UTF-8 reduces the work. No single after-state is required. |
| 8 | The security considerations of RFC 3986 apply. Overlong UTF-8, look-alike spoofing, a normalization mismatch, legacy percent-encodings, and a bidirectional misreading are warnings. The edition fixes no single processor after-state. |
| 9 | Acknowledgements. |
| 10 | The bibliography. The normative entries are the citations named above. |
| A | Design alternatives that were not adopted: new schemes, UTF-7, a new percent-encoding convention, and an in-band charset label. They are not the behavior of an IRI. |

Clauses 1.1, 2.1, and 2.2 are the whole closure, and that closure's specification classes are the identifier, the witness, and the grammar. The OWL modules are the formalization.
