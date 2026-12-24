# Lingua Naturæ

**An open format for describing nature, and the tools to work with it.**

## Why it exists

For centuries, naturalists have observed, measured, compared and written down what they saw. Their descriptions lie scattered over books, papers, spreadsheets and databases, each with its own words and its own order. You can read them, but you cannot put them together or ask them one question. Bringing two of them together is hard work, and it starts again whenever one of them changes.

When the structure changes, the data moves along. Lingua Naturae gives descriptions a common structure that people and programs can both read. The structure says what a description can hold: its parts, their properties and the values allowed. The data is what somebody recorded. Lingua Naturae is an open format, which says how a description is written down, and a tool that creates, checks, changes, shares and searches descriptions in that format. It is made for nature, and it works for anything that has parts and properties, from a leaf to a rock.

## Who it's for

- **Groups and projects** that have collected descriptions for years and don't want to rebuild them whenever their structure changes
- **Institutions and societies** that maintain a standard for their field
- **Specialists** who want to add their data to existing descriptions
- **Researchers and developers** who need descriptions in a form that programs can use

## At a glance

- **[Describe precisely.](#from-words-to-data)** A description has parts, properties and values. A value can be a number with its unit, a range or a term from a list, and it can say under which condition it holds and where it comes from.
- **[Change the structure, keep the data.](#when-the-structure-changes-the-data-moves-along)** You rename, split or merge, and your descriptions move along. Where the tool cannot know what you meant, a person decides.
- **[Bring in what you have.](#getting-data-in-and-out)** Tables and plain text come in; every line that does not fit is named. Tables come out again.
- **[Work together and build on others.](#collaboration)** You use a published structure without copying it, add your own part, and see what a new version means for you before you take it.
- **[Publish versions.](#publishing)** A numbered version never changes and can be cited. What you mark as internal stays with you.
- **[Ask, and see why.](#ask-and-see-why)** One question runs over your own data and everything you have loaded. Each answer shows who says so, and from which source.

There are formats for descriptions, and there are shared vocabularies. What they leave to you is what happens to your data when the structure behind it changes. In Lingua Naturae that is part of the tool, for your own data and for data that builds on somebody else's structure.

## From words to data

Take one sentence of the description of a mushroom: "The cap of *Amanita muscaria* is bright red, 5–30 cm across and, when mature, plate-like." In Lingua Naturae it becomes three statements, each giving one value to one property.

```mermaid
flowchart TB
    T["Amanita muscaria"] --> CAP["Cap"]
    CAP --> C["color"]
    C --> O["term: bright red"]
    CAP --> D["diameter"]
    D --> R["range: 5–30 cm"]
    CAP --> S["shape"]
    S --> P["term: plate-like"]
    S --> Q["condition: when mature"]
```

- **A description is a hierarchy.** The thing described has parts, such as cap and stem; the parts have properties, such as color or diameter. You can describe a whole species or one single specimen, one old oak or the oak as a species, and the two are kept apart.
- **A building block is defined once** and used wherever it fits. What a surface can be, smooth or rough, holds for a leaf as well as for a shell. A picture is a block too, with its address, a fingerprint, a description and a license, so the tool can tell whether it is still there and still the same.
- **Values say what nature is like:**

| You want to say | For example |
|---|---|
| a number with its unit | 5–30 cm; whoever measured in inches keeps inches, and the two can be compared |
| a span or a range | red to orange; three to five |
| how often | usually; rarely seven |
| under which condition | when mature; only when young |
| what is not the case | never |
| that nobody has looked yet | not known, which is not a no |
| a term from a shared list | "rarely" and "selten" are the same term, in two languages |

- **Every statement can name its source,** down to the page and the sentence, or say that you saw it yourself. When two sources disagree, both stay, each with its name.
- **Units, places and names come from those who look after them.** When a species gets a new scientific name, your descriptions stay with it.

## When the structure changes, the data moves along

Knowledge moves, and sooner or later a structure has to be arranged differently. Then the old descriptions no longer fit. In Lingua Naturae they move along: this is the heart of it.

- **A better name** changes by itself in every description.
- **When one thing becomes two,** say one species turns out to be two, the tool cannot know which one you meant. As with a merge conflict in Git, it lists every description concerned, and a person decides, one by one or many at once; it is always a person, never an artificial intelligence. What nobody can tell any more stays as it was recorded. Nothing is guessed, and no description is lost.
- **You can try a change first** and see what it would do.
- **Every change is written down once,** with what happens to the data already there, and travels with the new version. So descriptions built on somebody else's structure move along the same way when that structure changes.

Version 1 records the color of the cap. Version 2 divides the cap into surface and flesh, because the two often differ: the red cap of the fly agaric has white flesh. Each recorded cap color goes to the surface unless its source means the flesh, and a person confirms it with the source's words in front of them. Where nobody can tell, the color stays as it was recorded.

```mermaid
flowchart LR
    subgraph V1["Version 1"]
        C1["Cap: color"]
    end
    subgraph V2["Version 2"]
        S2["Cap › Surface: color"]
        F2["Cap › Flesh: color"]
        K2["Cap: color, as recorded"]
    end
    C1 -- "by default, confirmed by a person" --> S2
    C1 -. "the source means the flesh" .-> F2
    C1 -. "nobody can tell" .-> K2
```

*An illustration: a part divided in two.*

## Getting data in and out

- **Enter and check.** You enter one value at a time, or bring a whole table. A value that does not fit is refused, and you learn why and what to do about it. The check tells you whether a description fits its structure and names what is still missing.
- **Tables in and out.** In a table, each line that does not fit is named and put right first. Tables come out again too.
- **Correct.** You rename, split and merge, and link one description to another. Most steps can be taken back; where a step is final, the tool says so first and asks.
- **Start from plain text.** You load each description as it stands, as one block of text. Then you look through many of them for what keeps coming back, such as leaf, flower and fruit, and sort the text into these broad parts. You do the same within each part, until color, shape and size have their places. What has found no place yet stays as text, so nothing is lost on the way. The tool does not find the structure for you; it keeps the text, the parts found so far and what is left over together, for people and for other programs.

```mermaid
flowchart LR
    T["A description<br/>as one block of text"] --> L["Leaf"]
    T --> F["Flower"]
    T --> R1["the rest, still text"]
    L --> C["color"]
    L --> S["shape"]
    L --> Z["size"]
    L --> R2["the rest, still text"]
```

## Collaboration

- **Work together.** Several people work on the same descriptions, each on their own computer. What they add comes together in a shared place, which can stay private for good. Only where two of them have changed the same thing does somebody have to decide.
- **Build on the work of others.** You take what somebody has published and add only what is yours, even a single detail. You copy nothing and wait for nobody. If you do not like how a part is arranged, you arrange it your own way and keep the rest. If you disagree with a statement, yours stands beside it, each with a name.
- **Take a new version when you are ready.** When they give out a new version, you first see what would change for you. You take it when you are ready, and your work moves along.
- **Give back.** You offer your part to those you build on. If they take it in, you are credited, and everybody who builds on them gets it too. If they say no, or never answer, your work stays as valid as it was. Whoever wants to go a different way continues under a name of their own.
- **Built from modules.** A structure, its data, units and places are each a module of their own, and you put together the ones you need.
- **An authority for each field.** Each field can be in the hands of those who know it, usually an institution or a society, who decide how it is described. Where a field has no authority, anybody can begin and connect the work to one afterwards. An authority can hand a part to specialists: the authority for trees can leave tree diseases to plant pathologists, who then keep that part under the rules of the field. An official catalog lists the modules that have been checked, checks them again from time to time, and shows which come from the authority for their field.

```mermaid
flowchart BT
    CORE["The format<br/><i>what a structure, a property, a value is</i>"]
    UNITS["Units"]
    PLACES["Places"]
    NAMES["Names"]
    TREES["Trees<br/><i>structure and data,<br/>kept by the authority for trees</i>"]
    DIS["Tree diseases<br/><i>kept by plant pathologists</i>"]
    YOURS["Your project<br/><i>only what you add</i>"]
    UNITS --> CORE
    PLACES --> CORE
    NAMES --> CORE
    TREES --> UNITS & PLACES & NAMES
    DIS --> TREES
    YOURS --> TREES
```

*Each arrow reads "builds on".*

```mermaid
sequenceDiagram
    participant A as Authority for trees
    participant Y as Your project
    A->>Y: version 1.0 of the structure
    Note over Y: you add only your own part
    A->>Y: version 2.0
    Note over Y: you see what it changes for you,<br/>and take it when you are ready
    Y->>A: you offer your part back
    alt taken in
        A->>Y: version 2.1 with your part, credited to you
    else not taken in
        Note over Y: your part stays valid in your project
    end
```

## Publishing

- **Numbered versions.** When your work is ready, you give it out as a numbered version, to a few people or to everybody. You see beforehand exactly what leaves.
- **Hold back what must stay private.** The exact place of an eagle's nest must not get around, because people could disturb the birds or rob the nest. You hold such things back; the rest goes out. Each statement can be for everybody, for your own group, or for a few people you name.
- **A version never changes.** A public one can be cited like a book. Everything in it has an address that shows what is said today and, with the version named, what was said then. What was wrong is put right in the next version. A copy that others already have cannot be called back.
- **Ordinary web space is enough** to publish. If you stop one day, somebody else can continue from your versions, under a name of their own.

```mermaid
flowchart LR
    W["Your work"] --> P{"What leaves?<br/>you see it first"}
    P -- "the rest" --> V["Version 1.0<br/>never changes, can be cited"]
    P -. "held back:<br/>the eagle's nest" .-> H["stays with you"]
    V --> N["a few people you name"]
    V --> E["everybody"]
    V -. "a correction" .-> V2["Version 1.1"]
```

## Ask, and see why

You put one question to everything you have loaded, your own work and that of others: which plants flower in May and grow on limestone? You narrow it down, sort and count, and the answer comes almost at once. If you ask for a country, its villages are included.

First comes what fits, then what is only possible, because two sources disagree or nobody wrote it down. What is missing never counts as a no. Each answer shows the reason, who says so, from which source, and how far it was checked. If a whole branch of the classification is not loaded, you are told.

| Plant | Answer | Why | Who says so |
|---|---|---|---|
| Species A | fits | flowers in May, grows on limestone | two sources, which agree |
| Species B | possible | one source says May, another June | both, each with its page |
| Species C | possible | nobody wrote down the soil | – |

*An illustration with made-up plants.*

## How it is built

Everything in Lingua Naturae is versioned: structures and data live under version control with their whole history, and every version you give out carries a number and never changes. At its core is a command-line tool that does everything, on plain files on your own computer, offline and without an account. On top of it run a graphical interface, an MCP server through which AI assistants work with your descriptions, and any program of your own: a script can do whatever you can.

## What it is not

- **Not one big collection.** Everybody keeps their own part; the data stays with the people who maintain it.
- **Not a judge.** "Valid" means that a description has the right form and that nothing required is missing. Whether it is true, people judge, and different opinions stand side by side, each with a name.
- **Not a list of what was seen where.** A single thing that you describe belongs here, with its place and day. A bare list of sightings does not.
- **It belongs to nobody alone.** The tool costs nothing and is open. What is published for everybody is free to use, for businesses too, and whoever gives it can ask to be named.

---

**This is a proposal. Happy to hear your thoughts.**
