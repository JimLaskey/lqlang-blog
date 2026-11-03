+++
date = '2026-11-03T11:07:00-04:00'
draft = false
title = 'Dialects: LQ and AI Interleaved'
author = 'Jim Laskey'
tags = ["programming", "coding", "ai", "claude", "dataflow", "languages", "visual-programming", "future-of-code", "programming-languages", "howto", "LLM", "dialects", "natural-language"]
+++

Every post in this series has argued from the same premise: text is a translation layer between how people think and how machines execute. Dataflow is the native representation for both. But there's always been an implied question: if the goal is to eliminate translation layers, why stop at visual nodes? Why not state what a node should do in *plain language* and let the compiler handle the rest?

That's what dialects do.

## What Is a Dialect?

A **dialect** is a way to introduce a different syntax into an LQ graph. The default dialect is LQ itself — nodes with typed terminals, connections, closures, the visual dataflow model covered throughout this series. But a dialect can be anything the compiler knows how to translate into LQ.

The first dialect is **natural language**.

A natural language node looks like any other node in the graph — a rounded rectangle with a label. The difference is that the label is a sentence in English (or any language an AI model understands) rather than a method name. The LQ compiler sends that sentence to an AI model, which generates the equivalent LQ code. The generated code is compiled to IR, optimized, and emitted as native code through LLVM — exactly the same pipeline as hand-built LQ nodes.

The natural language and the LQ nodes coexist in the same graph. They share connections. They share typed terminals. The compiler handles the translation transparently. The programmer chooses the dialect per node — LQ where precision matters, natural language where intent is clearer than implementation.

## A Worked Example

Here's a complete program that creates an in-memory SQLite database, populates it with people, queries them in order, and prints the results — written in natural language:

<figure style="text-align: center;">
    <img alt="SQLite database manipulation using English natural language dialect nodes interleaved with LQ nodes" width="100%" src="/blog/images/tutorial9.1.png">
    <figcaption>SQLite database manipulation — English natural language nodes interleaved with regular LQ</figcaption>
</figure>

Read the graph top to bottom:

1. **"open a database in memory"** — a natural language node. The compiler translates this into the LQ calls that initialize an in-memory SQLite database. The database handle flows out through the output terminal.

2. **"create a people table with an integer id and a text name"** — another natural language node. The database handle flows in from above. The AI generates the SQL `CREATE TABLE` statement and the LQ code to execute it. The sentence *is* the specification.

3. **A table node** — standard LQ. Four rows of data: Carol/3, Alice/1, Dave/4, Bob/2. The table node produces an array of records with typed columns (`name: String`, `id: i64`). No AI involved here. The data is explicit, structured, and statically typed.

4. **"add each person to the people table"** — natural language again. The array of records flows in from the table. The database handle flows in from above. The AI generates the `INSERT` logic. The phrasing "each person" implies iteration — the compiler infers the forEach pattern from the natural language and the input types.

5. **"fetch the names of everyone in the people table, in id order"** — a natural language query. The AI generates the `SELECT` statement with an `ORDER BY` clause. The result flows out as an array of names.

6. **"print each person"** — natural language. The array flows in. The AI generates the iteration and output. Done.

Six nodes. Three are natural language. One is a table literal. The dialect is per-node, not per-program. Natural language nodes and LQ nodes share the same connections, the same type system, the same compilation pipeline.

## Ou en Français

The natural language dialect isn't English-specific. Here's the same program in French:

<figure style="text-align: center;">
    <img alt="SQLite database manipulation using French natural language dialect" width="100%" src="/blog/images/tutorial9.2.png">
    <figcaption>the same program — in French</figcaption>
</figure>

"Ouvrir une base de données en mémoire." "Créer une table des personnes avec un identifiant entier et un nom en texte." "Ajouter chaque personne à la table des personnes." The AI model understands French just as well as English. The table node even uses `nom` instead of `name`. The compiler doesn't care what human language the sentences are written in — the AI translates to the same LQ code either way. Same graph structure. Same compiled output.

A programmer in Paris and a programmer in Toronto can write the same program, each in their own language, and the compiler produces identical native code from both.

## The Equivalent LQ

For comparison, here's what the compiler generates — the same program expressed entirely in explicit LQ nodes:

<figure style="text-align: center;">
    <img alt="Equivalent LQ code for the SQLite database program" width="100%" src="/blog/images/tutorial9.3.png">
    <figcaption>the equivalent LQ — what the natural language compiles to</figcaption>
</figure>

`dbOpen(where)` with `":memory:"`. A `CREATE TABLE` SQL string fed to `dbExecute(db, make)`. An `INSERT INTO` statement with `?` placeholders fed to `dbInsert(db, add, row)`. A `SELECT` query fed to `dbQuery(db, ask)`. The table node produces `[person.id, person.name]` pairs that fill the placeholders.

This is the code the AI generates from the natural language — and the code the compiler would produce from hand-written LQ nodes. Three representations of the same program: English sentences, French sentences, explicit LQ. All three compile to the same native binary.

## How the Compiler Handles It

The compilation process for a natural language node is straightforward:

1. The compiler encounters a node tagged as a dialect node.
2. The node's label text, along with the **types flowing into its terminals** and the **available methods in scope**, are sent to an AI model as context.
3. The AI generates equivalent LQ code — regular nodes, connections, and closures.
4. The generated LQ is inserted into the graph in place of the dialect node.
5. Compilation proceeds normally — type checking, IR generation, LLVM optimization, native code emission.

The context is what makes this work. "Add each person to the people table" is unambiguous because the compiler tells the AI that one input is an array of `{name: String, id: i64}` records and the other is a SQLite database handle. The natural language is interpreted *in context*, not in a vacuum.

After translation, the dialect node is gone. The compiled binary contains no trace of natural language — just the same native code that hand-written LQ would produce. The dialect is a compile-time concept that dissolves before the first instruction executes.

## Why This Matters

**Intent over implementation.** "Create a people table with an integer id and a text name" is a specification, not code. The programmer states what should happen. The AI decides how. If the underlying SQLite API changes, the natural language stays the same — the AI generates updated code. The intent is stable even when the implementation shifts.

**Gradual precision.** A program can start as entirely natural language — sketching the logic in sentences — then have individual nodes replaced with explicit LQ as precision becomes important. The graph doesn't care. Each node is independently dialect-tagged. Natural language for database setup, explicit LQ for business logic, natural language for output formatting. The mix is whatever the problem demands.

**Context-aware translation.** The AI doesn't translate each node in isolation. The compiler provides the type context — what data flows in, what methods are available, what the surrounding graph looks like. That context eliminates ambiguity that would plague a standalone natural language prompt.

**Zero runtime cost.** Natural language nodes compile to the same LLVM IR as hand-written LQ. No interpreter. No runtime overhead. No "AI mode" versus "native mode." The dialect disappears at compile time.

## Dialects Beyond Natural Language

Natural language is the first dialect, but the mechanism is general. A dialect is any syntax the compiler can translate into LQ — given the right translator.

Future dialects could include SQL (translated directly, without the AI intermediary), regular expressions (compiled to matching nodes), domain-specific notations (music, chemistry, mathematics), or even fragments of other programming languages (embed a Python expression in an LQ graph and let a translator convert it). Each dialect plugs into the same compiler pipeline. Each dialect's output is LQ IR. The execution is always native.

The dialect system turns LQ from a single visual language into a **polyglot graph** — a program where each node speaks whatever language best expresses its intent, and the compiler assembles the whole thing into a single native binary.

## Full Circle

The first post in this series — [Spock Does NOT Code in ASCII](/blog/spock-does-not-code-in-ascii) — argued that text-based programming forces a translation from how people think to how machines execute. [Robots Dream in Dataflow](/blog/robots-dream-in-dataflow) argued that AI thinks in graphs. [Coders Dream in Dataflow Too](/blog/coders-dream-in-dataflow-too) argued that humans do the same.

Dialects close the loop. The human writes in natural language. The AI translates to dataflow. The compiler emits native code. Nobody had to write a text program. Nobody had to flatten a graph into sequential instructions.

The programmer says what should happen. The graph shows how. The machine runs it.
