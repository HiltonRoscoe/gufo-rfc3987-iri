# Clause-to-phase map

RFC 3987, January 2005. Internationalized Resource Identifiers (IRIs). No erratum is in force. The tracked copy is `references/rfc3987.txt`.

Normative documents incorporated by reference, pinned when a public text exists:

| Document | Where it is pinned | Row |
|---|---|---|
| RFC 3986, STD 66, January 2005 | imported ontology `https://hiltonroscoe.com/ns/gufo/uri#` at `e6c81c5180e49a55c62c22b25b7f448e4aabeb1f`; text also in `references/rfc3986.txt` | T5. The cited edition is the modeled edition. Import `uri:URI`. Do not declare a second URI class. |
| RFC 2234, ABNF, November 1997 | `references/rfc2234.txt` | T4. Citation. No ontology models that edition. `https://hiltonroscoe.com/ns/gufo/abnf#` tracks RFC 5234 and is not imported. |
| RFC 3629, UTF-8, STD 63, November 2003 | `references/rfc3629.txt` | T4. Citation. `https://hiltonroscoe.com/ns/gufo/utf8#` is not imported. |
| RFC 3490, IDNA, March 2003 | `references/rfc3490.txt` | T4. Citation. No ontology. The domain-name operation is not a class. |
| RFC 3491, Nameprep, March 2003 | `references/rfc3491.txt` | T4. Citation. No ontology. |
| RFC 2119, March 1997 | `references/rfc2119.txt` | T4. Citation. Keyword convention only. |
| ANSI X3.4-1986 | no local text | T4. Citation. |
| ISO/IEC 10646:2003, December 2003 | no local text | T4. Citation. The character-code chart is not axiomatized. |
| Unicode 4.0.1, March 2004 | no local text | T4. Citation. |
| UAX #9, March 2004 (tr9-13) | no local text | T4. Citation. The bidirectional algorithm is not a class in this phase. |
| UAX #15, April 2003 (tr15-23) | no local text | T4. Citation. `https://hiltonroscoe.com/ns/gufo/uax15#` is not imported. |

The board also names Legacy Extended IRIs. RFC 3987 does not incorporate that note. It is cited anyway, and it is not a second language:

| Document | Where it is pinned | Row |
|---|---|---|
| Legacy extended IRIs for XML resource identification, W3C Note, 3 November 2008 | `references/leiri-20081103.html` | T4. Citation. No LEIRI class. The note is not axiomatized. |

## How this ontology refers to others

The rows above are copied into the comment of `ontology/foundational.ttl` before the class axioms.

| Construct | Relation | Where it is written |
|---|---|---|
| gUFO | Import | Every core module. Not a reference-table row. |
| markup | Import | The spine. Publication, formal language, constraint, violation, amends, and alignsWith. Not a reference-table row. |
| URI identifier | Import `uri:URI`, and `uri:URI rdfs:subClassOf iri:IRI` | No IRI axiom in this module is false of a URI. The URI repertoire axiom is false of `iri:IRI`, so `iri:IRI` is not a subclass of `uri:URI`. `iri:IriBeyondUsAscii` is the witness and is disjoint with `uri:URI`. |
| URI grammar | `iri:IriSyntax markup:alignsWith uri:UriSyntax` | This URI axiom is false of the IRI rule-set: unreserved characters are only the ASCII repertoire. Not a subclass. The triple is only in `ontology/alignment.ttl`. |
| IRI grammar | Narrowing `iri:IriSyntax` of `markup:FormalLanguage` | No owner axiom is false of this class. |
| IRI-to-URI mapping | Recorded | Section 3.1. The identity case is the subclass axiom. The transduction is not OWL. |
| URI-to-IRI conversion | Recorded | Section 3.2. |
| LEIRI | Citation `iri:leiriNote` | W3C Note of 3 November 2008. Not a second language. |

How a class uses gUFO is recorded in `gufo-harness/docs/gufo-use-rules.md`. This spine has no `gufo:Kind` of `gufo:Object`.

## Axiom test

Every URI is an IRI only if every IRI axiom is true of every URI.

- The IRI grammar includes the URI repertoire: `iunreserved` adds `ucschar` to the ASCII unreserved characters, and the shared productions are the URI productions.
- A URI's character sequence contains no character outside US-ASCII, so it contains no bidirectional formatting character and no private-use character.
- The IRI-to-URI mapping leaves a URI unchanged.

No IRI axiom in this module fails of a URI, so `uri:URI` is a subclass of `iri:IRI`. An IRI may contain a character outside US-ASCII, which fails the URI repertoire axiom, so the subclass does not run the other way and the classes are not aligned as the same individual class.

## Phases

| Phase | Module | Leaves |
|---|---|---|
| P1 | `ontology/foundational.ttl` and `ontology/alignment.ttl` | 1.1 and 2.1 encoded by `iri:IRI` (2.1 also by `iri:IriBeyondUsAscii`). 2.2 encoded by `iri:IriSyntax`. 3.1 and 3.2 recorded. |

Sections other than these leaves are not claimed in this phase. Comparison (section 5) and bidirectional rendering (section 4) are later phases. They are not closed here.

The leaf enumeration is `ontology/clauses.ttl`. Coverage is `ontology/coverage.ttl`. One entry per leaf. Predicates are the `cov` vocabulary at `https://hiltonroscoe.com/ns/gufo/coverage#`. Individuals stay in this namespace, and coverage local names use `Coverage-`.

## Leaf rules

- A numbered section with no child section is a leaf.
- The opening of a section that has children is its own leaf when that opening states a normative definition.
- Status is `encoded`, `shacl-encoded`, `term-encoded`, `regex-encoded`, `recorded`, or `not-applicable`.
- `recorded` needs `nonAxiomatizationRationale`. A normative production is not closed by a boilerplate rationale.
- `not-applicable` is only a numeric limit, and the manifest leaf sets `numericLimit true`.
- Pin the edition in `references/` before adding a leaf. The gate re-extracts each HTML, XHTML, XML, and text file there. `ontology/extracted-manifest.txt` is that extraction, including section ids and production ids. `ontology/provisions.tsv` is the requirement rows. A `MUST`, `MUST NOT`, `REQUIRED`, `SHALL`, or `SHALL NOT` sentence cannot be closed by "not an axiomatizable concept", "not axiomatized as an ontology element", "motivational/informative", or "recorded elsewhere".
- Competency questions live in `cq/foundational-cq.ttl` and use `https://hiltonroscoe.com/ns/gufo/cq#`. A negative is `cq:form` `inconsistency` or `disjoint`. An expected count of 0 does not pass.

## Type / token

`iri:IRI` is the type. `iri:sampleUri` is one URI token, entailed to be an IRI. `iri:sampleBeyond` is one token that is an IRI and not a URI. The grammar is one abstract individual, `iri:genericIriSyntax`, of the type `iri:IriSyntax`. The publication `iri:rfc3987` defines that individual. The publication is an object. The grammar is not that object. An IRI is not a quality and does not carry a literal.
