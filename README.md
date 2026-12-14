# Lingua Naturæ

**Made for nature, open to anything with a structure.**

For centuries, naturalists have observed, measured, compared and written down what they saw. Their work describes the flora, fauna and funga of the world. Yet this knowledge is scattered across thousands of works, each in its own words and its own order. It can be read, but it cannot be combined, queried or easily built upon.

Lingua Naturae is an open set of tools and schemas for describing nature, and anything else worth describing in a structured way. It turns descriptions into structured, machine-readable statements. Recognized institutions maintain its domains, specialists extend it, and it grows with our understanding of nature, like a mycelium.

Fungi are the first domain and serve as the example throughout.

## What it gives you

Descriptions written to be read become data you can compare, query, cite and build on.

- **Sources that never met, side by side.** With one schema, a stem height measured on a specimen and one read in a paper land on the same property. One question, «red cap, white gills, a ring?», runs across every dataset you choose and answers *yes*, *no* or *possible*.
- **The schema changes. Your records come along.** Every change ships a map of how existing records move, applied alike in every copy: clear cases move on their own, unclear ones go to a person. Nothing is guessed.
- **Every statement can answer «says who?»** It shows the module it comes from and can name its source, down to the page and the exact words. Where sources disagree, both stay on record.
- **Add what's missing, without copying the rest.** Build on an authority's schema in your own module. What the authority adopts joins its next release, for everyone; the rest stays valid in yours.
- **Share the facts, keep the text.** Each statement is public, internal or shared with named partners: the facts taken from a copyrighted source can go public while its text stays internal.
- **No lock-in, not even to Lingua Naturae.** Every structure, term and record has a persistent web address. Published releases are plain files with a DOI, readable without Lingua Naturae software; RDF and Darwin Core are generated from them. If a maintainer stops, anyone can fork the module from its releases.

**The missing piece.** DELTA and SDD encode descriptions, ontologies share terms, clinical standards share versioned building blocks. None migrates the records built on them, in every copy, when the structure changes. Lingua Naturae does.

## From words to data

Take the sentence «The cap of *Amanita muscaria* is red to orange, with a diameter of 10–20 cm when mature». In Lingua Naturae it becomes two **statements**, each giving one value to one property:

```mermaid
flowchart TB
    T["Amanita muscaria"] --> CAP["Cap"]
    CAP --> C["color"]
    C --> O["span: red to orange"]
    CAP --> D["diameter"]
    D --> R["range: 10–20 cm"]
    D --> Q["condition: when mature"]
```

- **A description is a hierarchy.** The subject (here a species; it could as well be a single tree or a whole park) has structures such as cap and stem; structures have properties such as color or diameter.
- **Values say what descriptions say:** a span («red to orange»), a range with its unit («10–20 cm»), a condition («when mature»), and also a choice («red or orange»), a combination («zoned orange and brown») or an absence («ring absent»).
- **Values mean the same everywhere.** Numbers carry their unit; words such as «red» or «rarely» are terms from shared vocabularies, so «selten» and «rarely» are one term.
- **Sources line up.** A second source, in other words or another language, lands on the same properties, so the two can be read side by side, each statement with its source.

## Everything is a module

The rules of what can be described (the **schema**) and the descriptions themselves (the **records**) come in **modules**: packages with their own maintainer and their own version numbers. Modules build on each other.

```mermaid
flowchart BT
    CORE["Core<br/><i>the grammar: what a structure,<br/>a property, a value is</i>"]
    UNITS["Units<br/><i>meter, gram …</i>"]
    SCALES["Scales<br/><i>rarely, often, doubtful …</i>"]
    MORE["Places, languages …"]
    FUNGI["Fungi<br/><i>schema and species records,<br/>by the fungi authority</i>"]
    TOX["Toxicology group<br/><i>toxins and symptoms</i>"]
    MAP["Mapping project<br/><i>its finds</i>"]
    UNITS --> CORE
    SCALES --> CORE
    MORE --> CORE
    FUNGI --> UNITS & SCALES
    TOX --> FUNGI
    MAP --> FUNGI
```

*Each arrow reads «builds on».*

- **The core** is the grammar. It knows what a structure, a property and a value are, and nothing about fungi or trees.
- **Reference modules** hold what many domains share: units (built on QUDT), scales for words like «rarely» or «doubtful», languages, places (from GeoNames).
- **Domain modules** describe a subject area, such as fungi or trees. Each is maintained by its **domain authority**: whoever the field recognizes for it, usually a scientific institution or society.
- **Your own module** holds what you add.
- **Every maintainer owns the web address of its modules** and hosts them where it likes.
- **Every module you use is pinned to one exact release.** A release never changes, so nothing shifts under your data.

## Build on it, without copying it

Nobody writes into a module they do not own. You build on it in your own module, which points to the original by its web addresses and holds only what you add. Everything else stays with its maintainer and follows their releases.

A toxicology group uses the fungi authority's schema and adds what the authority does not have: the toxins a species contains and the symptoms they cause.

```mermaid
flowchart LR
    subgraph AUTH["Fungi authority"]
        S["Species"] --> CAP["Cap"]
        S --> STEM["Stem"]
    end
    subgraph TOX["Toxicology group: only what it adds"]
        T["Toxicity"] --> T1["toxins"]
        T --> T2["symptoms"]
    end
    T -. "added to" .-> S
```

Its own module can also speak about the authority's records. It can **add** what it knows beside them, **disagree** with a statement, giving its own value and source, or **report an error** to the authority. Readers see every statement with the module it comes from; nothing is overwritten silently.

## Give back

Good additions can flow back. A group sends the authority a proposal: a **correction** (a statement it holds wrong, with its evidence) or a **contribution** (something new, with its data). If the authority adopts it, it becomes part of the next release, for everyone. If not, it stays valid in the group's own module.

```mermaid
flowchart TB
    A1["Fungi schema 1.0"] -. "extended by" .-> W["Toxicology group adds<br/>toxicity"]
    W -- "proposes" --> R{"Authority reviews"}
    R -- "adopted" --> A2["Fungi schema 1.1<br/>with toxicity"]
    R -- "not adopted" --> K["stays in the group's module,<br/>still valid"]
```

## Fork it

Sometimes building on is not enough: a group wants to take a module in its own direction, or its maintainer stops. Then the module can be **forked**: continued under a new name, from a copy or from its published releases alone. Identifiers keep their last part, so a record printed on a label or cited in an old paper can still be traced to its new home. Original and fork may live side by side; from then on they exchange changes by proposals.

```mermaid
flowchart LR
    O1["Original 1.0"] --> O2["Original 2.0"] --> O3["Original 3.0"]
    O2 -. "fork" .-> F1["Fork 2.1<br/>under a new name"] --> F2["Fork 2.2"]
```

## A schema that can change

Knowledge moves. New characters are studied, terms are refined, a structure turns out to need finer division. A schema that cannot change becomes obsolete; one that changes without control breaks the data built on it. Lingua Naturae is therefore versioned the way software is.

```mermaid
flowchart LR
    P["Proposal"] --> RV["Review<br/>by the authority"]
    RV --> REL["Release<br/>new version + migration map"]
    REL --> MIG["Migration<br/>clear cases move"]
    MIG --> CHK["Check<br/>unclear cases go to a person"]
```

The version number tells what kind of change it is: an addition keeps every record valid; a change after which records need work is marked as breaking. Every change ships with a **migration map** that says how existing records move, and everyone who holds such records runs the same map: the authority, every module built on it, every copy. A certain change, such as a rename, needs no check: existing records stay valid as they are.

**A change that needs a person.** Version 1 records color on the cap. Version 2 divides the cap into surface and flesh, because the two often differ in color: the fly agaric's red cap has white flesh, orange-yellow just beneath the skin. Existing cap colors go to the surface by default, but some sources may mean the flesh. So each statement goes on a worklist with its source and its words, and a person confirms the surface or picks the flesh.

```mermaid
flowchart LR
    subgraph V1["Version 1"]
        C1["Cap: color"]
    end
    subgraph V2["Version 2"]
        S2["Cap › Surface: color"]
        F2["Cap › Flesh: color"]
    end
    C1 -- "by default, confirmed by a person" --> S2
    C1 -. "if the source means the flesh" .-> F2
```

- **Additions never break anything.**
- **Nothing is deleted.** A replaced element points to its successor, so old links keep working.
- **Every record knows the version it follows.**

## One question, many datasets

Because every statement hangs on a defined property, one question such as «all species with a red cap, white gills and a ring» runs across any datasets read together: your own, those you build on, any published ones you list. It answers *yes*, *no*, or *possible* where the data leaves room, for instance when two sources disagree.

## Private first, open when ready

- **Everything runs on your own machine,** and your work stays private until you choose to publish it.
- **Each statement is public, internal or restricted,** and publishing filters accordingly: a lab, for instance, shares its toxin data only with a poison center.
- **Published releases are plain files** at the maintainer's web address, archived with a DOI: readable without any Lingua Naturae software, citable for good.
- **Other formats are generated** from them, such as RDF or Darwin Core, so existing tools can use the data.

## Where the structure comes from

A hierarchy designed from first principles will miss things. Lingua Naturae derives it from what is already known: existing descriptions are broken down into single statements, and each is sorted by the structure and property it describes. Across many descriptions, the structures and their order emerge. The domain authority then reviews this draft with its own expertise. The method is being developed on fungi and will be published, so other fields can follow the same path.

## Roadmap

1. **Tools.** Identifiers, validation, releases and migration, and building on another's schema.
2. **Fungi.** A reference schema for macrofungi, built from current knowledge.
3. **Method.** Published, so other fields can repeat it.
4. **Extensions.** The first working groups build on the reference schema.
5. **A second domain.** Another group of organisms, to show that the approach is general.

## Status and contributing

Lingua Naturae is at the concept stage: the design is written down, nothing is built yet. The tool and the first reference modules, units and scales, get their own repositories: private at first, then public under free licenses. One maintainer for now; from the first public release, two maintainers and a written governance that says who decides.

Licenses: Lingua Naturae's own schemas and data CC BY 4.0; tool code MIT.

Comments, criticism and expressions of interest, especially from institutions and specialists, are very welcome. Please open an issue.
