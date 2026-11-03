# Mr. Spock Does Not Code in ASCII

## Why the future of programming looks nothing like a text file

**Jim Laskey**

---

### Talk abstract (for the department listing)

Programming is the last engineering discipline that works almost entirely in one-dimensional text. The habit dates from card readers and line printers, hardware that has been gone for half a century, and it has survived every change in how people interact with machines since. Two current changes put it under real pressure. The dominant computing devices no longer have keyboards, and the code that keyboards were for is increasingly written by language models rather than by hand. When the machine types, the case for a syntax designed for typing collapses. What remains is the need to see the structure of a computation, edit its connections, and verify its behaviour, and those are tasks that a diagram serves better than a text file.

This talk makes the case for diagrammatic dataflow programming as a general-purpose, natively compiled medium. It reviews why earlier visual languages stalled, and argues that the reasons were specific: domain focus, no route to native code, no textual interchange form, and hardware built around a keyboard. It then describes LQ, a dataflow language in which closures are structural elements that the compiler dissolves into ordinary branches and calls, spatial arrangement carries meaning, layout carries none, and one text form serves both the compiler and the language model that writes the program. The talk closes with what is still open: readership, scale, and the empirical evidence a claim like this one owes its audience.

---

### Abstract

Textual source code is a design decision made for 1950s peripherals and never revisited. This paper argues that the decision is now due for review. Three observations drive the argument. First, the physical constraints that made text the only possible representation of a program disappeared decades ago. Second, the keyboard is no longer the default input device for most of the world's computer users. Third, large language models are taking over the act of typing code, which removes the last practical justification for a text-optimised syntax. What a programmer does after that shift, describing intent, reviewing structure, and verifying behaviour, is spatial work. The paper reviews the evidence for and against diagrammatic representations of programs, gives an honest account of why earlier visual languages did not displace text, and presents LQ, a diagrammatic dataflow language compiled to native code through LLVM, as an existence proof that the identified failure modes can be designed out. It closes with the open problems that remain.

**Keywords:** visual programming, dataflow, diagrammatic reasoning, compilers, LLVM, AI-assisted programming, human-computer interaction.

---

### 1. Introduction

It is 2026 and we still write `if (x > 0) { return true; }` into a monospaced editor. Every other interface to a computer has been reinvented at least once: touch, voice, gesture, spatial displays. The act of programming has not moved. It is still a sequence of characters, typed one at a time, into a rectangle.

The usual defence is that text is optimal. I do not think that is true. Text is familiar, and in computing, familiarity is the most durable form of inertia. This paper sets out why the familiar representation was chosen, why the reasons for it no longer hold, and what a replacement built for the present looks like.

The argument is deliberately polemical. It is also meant to be checkable. Where I make a historical or empirical claim I cite the source, and where the evidence cuts against me, I say so.

### 2. The teletype hangover

Textual programming languages descend from the peripherals of the early 1950s. Hopper's A-0 system ran on UNIVAC I in 1952 and was described that year at the first ACM national meeting [1]. Its input was a sequence of subroutine codes and arguments; its output went to tape and a printer. FORTRAN, five years later, was designed for punched cards and line printers, and its fixed column layout is a direct trace of the card [2]. Given a card reader for input and a printer for output, a program had to look like text. Nothing else was possible.

Those constraints evaporated a long time ago. A modern display renders millions of pixels at 120 frames per second. Multi-touch surfaces and styluses give sub-millimetre input. GPUs composite thousands of objects per frame without effort. And the dominant representation of computation is still a left-to-right, top-to-bottom stream of glyphs in a fixed-width font.

That is not tradition. It is an unexamined default.

### 3. The keyboard is leaving the room

The GSMA counts 5.8 billion unique mobile subscribers, about 70 percent of the world's population, and 4.7 billion people who reach the internet through a mobile device [3]. For most of them, the phone is the computer. Many have never owned a machine with a physical keyboard attached.

If any of those people want to program, to express logic or define behaviour, we hand them a miniature on-screen QWERTY keyboard and ask them to reproduce a syntax exactly, semicolons included. Ko and colleagues, surveying end-user software engineering, put the population of people who write programs of some kind, spreadsheets and macros included, far above the population of professional developers [4]. The gap between the two is a measure of how exclusionary the professional tools are.

We made computing universal and left programming exclusionary. Touch-first, keyboard-optional computing is not a trend to be waited out. It is the settled state of the hardware. The question is not whether programming adapts to it. The question is why it has not already.

### 4. What diagrams get right

A computation that filters a list, transforms each element, and reduces the result is a graph: operations joined by data dependencies. Writing it as a sequence of lines imposes an order the computation does not have. The reader has to reconstruct the dependency graph from the text and hold it in their head.

A diagram shows the graph. The structure is the syntax.

This is an old observation with a solid literature behind it. Sutherland's 1966 thesis is the first working graphical dataflow programming system [5]. Dennis formalised dataflow as a model of computation in 1974 [6], and Kahn gave the semantics of networks of processes communicating over channels the same year [7]. Backus, in his Turing lecture, asked whether programming could be liberated from the von Neumann style of one word at a time through one bottleneck, and proposed a functional style whose programs compose like a wiring diagram [8]. Johnston, Hanna and Millar survey the whole dataflow language line up to 2004 [9].

The cognitive claim is also old and also supported. Larkin and Simon showed that a diagram and a sentence can carry the same information yet differ enormously in the work needed to use it, because a diagram groups related facts by location and lets the reader find them by looking rather than by search [10]. Dataflow diagrams are exactly this: what depends on what is answered by following a wire, not by scanning for a name.

In a diagrammatic dataflow language, nodes are operations, terminals are inputs and outputs, and wires carry values. There is no invisible control flow hidden behind a syntactic convention. There is no separate step of parsing text into a tree and then interpreting the tree as a graph. The diagram is the program.

### 5. What diagrams get wrong

An honest version of this argument has to engage the counter-evidence, and there is some.

Petre found that experienced readers of graphical programs rely heavily on secondary notation, meaning layout, grouping and spacing that carry no formal meaning, and that novices cannot read the graphics at all until they have learned those conventions [11]. Looking is not seeing. Green and Petre's cognitive dimensions framework gives the vocabulary for the specific ways a visual notation can hurt: viscosity, hidden dependencies, poor visibility at scale [12]. Whitley's review of the empirical studies up to 1997 found the evidence for visual languages mixed, with clear wins for some tasks and clear losses for others [13]. Moody's later work argues that most software engineering notations were designed with no theory of visual perception at all [14].

Two lessons follow. Layout has to be either meaningful or free, never a little of both. And a visual language needs abstraction mechanisms that keep a large program from becoming a wall of wire. Both are design problems, and both are addressed below.

### 6. AI changes the equation

AI code generation is a text-to-text operation. A programmer describes what they want in natural language and a language model produces source code [15]. It works because language models are extraordinary at manipulating token sequences, and in a controlled experiment, developers with a model-backed assistant finished a well-specified task about half again as fast as those without one [16].

Consider what that does to the programmer's job. It is no longer to type `for (int i = 0; i < n; i++)`. The machine types that. The job is to describe intent, review the result, and verify that the behaviour is right. Sarkar and colleagues argue that this is a new way of programming with its own properties, not pair programming and not search and reuse [17].

Describing intent, reviewing structure, and verifying flow are spatial tasks. AI does not eliminate the need for programming languages. It eliminates the need for typing them. And once typing is out of the picture, the entire rationale for a text-optimised syntax goes with it. What remains is the need to see the structure, edit the connections, and understand the flow. A diagram does all three better than a text file.

There is a practical consequence. Point a model at a dataflow diagram and ask for error handling around a pipeline. The result should restructure the diagram in front of the reader. No diff to parse, no merge conflict on line 347. The change is spatially local and immediately visible. That requires the diagram to have a text form the model can read and write, which is one of the design decisions in the next section.

### 7. "But visual programming has been tried"

Yes, and most of the attempts did not displace text. The reasons are specific.

LabVIEW is the most successful visual language in commercial use, and it has compiled diagrams directly to machine code since version 2 in 1990 [18]. It was never intended as a general-purpose language; Kodosky set out to build a tool for scientists and engineers automating test and measurement, and its history is inseparable from that domain. Simulink is similarly a control and signal modelling tool that generates C. Scratch is pedagogical by design, and successful at what it set out to do [19]. Prograph was the serious general-purpose attempt: a compiled, object-oriented, pictorial dataflow language whose 1989 paper is titled, with admirable directness, "a step towards liberating programming from textual conditioning" [20]. It was a fine language and a commercial failure, and the market it failed in was one where every programmer had a keyboard, a large monitor, and no expectation of touch input.

The pattern across that generation is a graphical surface on a textual or domain-specific core, a proprietary file format nothing else could read, and no theory of how the diagram should scale. None of those conditions is intrinsic to the idea.

### 8. LQ: a diagrammatic language built for the present

LQ is a general-purpose dataflow language whose programs are diagrams. It exists as a working compiler, a native IDE, and a corpus of several hundred test programs. The design decisions that answer sections 5 and 7 are these.

**Closures are the structural unit.** A closure is a node containing a subgraph, with input terminals, an internal graph, and output terminals. Control flow is built from closures placed under an expression: a conditional is an `if` expression with a stack of closure nodes beneath it, one per arm; try and catch are an expression above two closures; iteration is an annotation on an input that says each element flows through the body in turn. The compiler recognises these arrangements structurally and lowers them to ordinary branches and calls. There is no interpreter and no runtime graph walk. A closure value that escapes is a code pointer and a capture object; a closure consumed in place costs a direct call.

**Spatial arrangement carries meaning; layout carries none.** Placing a literal against a node makes it that node's argument. Stacking values makes an array. Placing closures in a column under an expression makes them its arms. Those relationships are explicit in the program, recorded as grouping, and they are what the compiler reads. The coordinates of a node on the canvas are never consulted for meaning. Execution order within a scope is the order in which nodes are listed, constrained by dataflow, and geometry never breaks a tie. This is the answer to Petre's secondary notation problem: layout is free, so a reader may arrange for comprehension, and the arrangement cannot silently change what the program does. A file with no coordinates at all is a valid program, and the tools lay it out fresh.

**One text form, two readers.** Every LQ program has a canonical textual form. It is not a scripting language with a graph bolted on; it is a serialisation of the graph, and the compiler reads nothing else. The IDE reads and writes the same text by calling the compiler, so there is one parser and one writer, not two that drift. A language model writes that text. A human reads the diagram. The two views are the same program, and the round trip is byte-exact.

**Native code through LLVM.** The compiler lowers the graph to LLVM IR [21], links it with a C runtime, and produces a stand-alone executable. Types are inferred to a fixed point across the program. Every lowering failure emits a diagnostic and a placeholder and continues, so one pass reports as many errors as it can find. The runtime includes a windowing and drawing layer, and the test corpus includes interactive applications, a checkers engine, and a vector editor, written entirely as diagrams.

**Method budgets keep diagrams readable.** A method in LQ is expected to fit on a screen. The discipline that keeps it there is the one textual languages use for the same reason: split by stage, reuse one parameterised helper, return several values rather than threading a struct through. The visual grammar that expresses a three-node method expresses a three-hundred-method program without changing shape, because closures nest and methods compose.

This is not a node editor over a scripting language. It is a language designed for two-dimensional expression, targeting native code, with a text form so that the machine can write it too.

### 9. The other engineering disciplines

Electrical engineers draw schematics. Architects draw plans. Mechanical engineers draw assemblies. Each of those disciplines settled on diagrams because two dimensions carry more usable structure per unit of attention than one [10].

The counter-example is worth stating rather than hiding. Digital hardware design moved from schematics to hardware description languages, which are text, once designs grew past what a schematic could hold. That is the scaling problem of section 5 showing up in another field, and it is the same problem LQ's method budget and closure nesting are meant to address. Schematics did not lose because diagrams are worse. They lost because a schematic without abstraction does not scale, and the abstraction arrived first in text.

Software engineering remains the discipline in which literacy means reading and writing sequential text. Spatial reasoning, the most capable tool the human mind has, is kept out of the creative act on purpose.

Spock would look at a text editor and ask why we voluntarily discard a dimension of expression. He would find it illogical.

### 10. What is open

The claims above are design claims backed by a working system. They are not yet empirical claims about people, and a computer science audience is right to ask for those.

- **Readership.** Petre's finding about novices and secondary notation predates every design decision in section 8. Whether making layout free actually removes the problem, or only moves it, is a study that has not been run.
- **Scale.** The largest LQ programs are hundreds of nodes, not hundreds of thousands. Whether the method budget holds at that scale is unknown.
- **Models as authors.** The observation that a language model can write LQ's text form is true of any text form. Whether a model produces better programs when the target is a graph it cannot see remains to be measured.
- **Parallelism.** Dataflow admits parallel execution by construction [6, 9]. The current compiler lowers to sequential code. The model permits more than the implementation yet delivers.

The keyboards are leaving. The models are arriving. The diagrams have been waiting since 1966. It is time to find out.

---

### References

[1] G. M. Hopper. The education of a computer. In *Proceedings of the 1952 ACM National Meeting (Pittsburgh)*, pages 243–249. ACM, 1952. doi:10.1145/609784.609818.

[2] J. W. Backus, R. J. Beeber, S. Best, R. Goldberg, L. M. Haibt, H. L. Herrick, R. A. Nelson, D. Sayre, P. B. Sheridan, H. Stern, I. Ziller, R. A. Hughes, and R. Nutt. The FORTRAN automatic coding system. In *Papers Presented at the Western Joint Computer Conference*, pages 188–198. ACM, 1957. doi:10.1145/1455567.1455599.

[3] GSMA Intelligence. *The Mobile Economy 2025*. GSMA, 2025. https://www.gsma.com/solutions-and-impact/connectivity-for-good/mobile-economy/the-mobile-economy-2025/

[4] A. J. Ko, R. Abraham, L. Beckwith, A. Blackwell, M. Burnett, M. Erwig, C. Scaffidi, J. Lawrance, H. Lieberman, B. Myers, M. B. Rosson, G. Rothermel, M. Shaw, and S. Wiedenbeck. The state of the art in end-user software engineering. *ACM Computing Surveys*, 43(3):21:1–21:44, 2011. doi:10.1145/1922649.1922658.

[5] W. R. Sutherland. *The On-line Graphical Specification of Computer Procedures*. PhD thesis, Massachusetts Institute of Technology, 1966. https://dspace.mit.edu/handle/1721.1/13474

[6] J. B. Dennis. First version of a data flow procedure language. In *Programming Symposium, Proceedings Colloque sur la Programmation*, LNCS 19, pages 362–376. Springer, 1974. doi:10.1007/3-540-06859-7_145.

[7] G. Kahn. The semantics of a simple language for parallel programming. In *Information Processing 74: Proceedings of IFIP Congress 74*, pages 471–475. North-Holland, 1974.

[8] J. Backus. Can programming be liberated from the von Neumann style? A functional style and its algebra of programs. *Communications of the ACM*, 21(8):613–641, 1978. doi:10.1145/359576.359579.

[9] W. M. Johnston, J. R. P. Hanna, and R. J. Millar. Advances in dataflow programming languages. *ACM Computing Surveys*, 36(1):1–34, 2004. doi:10.1145/1013208.1013209.

[10] J. H. Larkin and H. A. Simon. Why a diagram is (sometimes) worth ten thousand words. *Cognitive Science*, 11(1):65–99, 1987. doi:10.1111/j.1551-6708.1987.tb00863.x.

[11] M. Petre. Why looking isn't always seeing: readership skills and graphical programming. *Communications of the ACM*, 38(6):33–44, 1995. doi:10.1145/203241.203251.

[12] T. R. G. Green and M. Petre. Usability analysis of visual programming environments: a 'cognitive dimensions' framework. *Journal of Visual Languages and Computing*, 7(2):131–174, 1996. doi:10.1006/jvlc.1996.0009.

[13] K. N. Whitley. Visual programming languages and the empirical evidence for and against. *Journal of Visual Languages and Computing*, 8(1):109–142, 1997. doi:10.1006/jvlc.1996.0030.

[14] D. L. Moody. The "physics" of notations: toward a scientific basis for constructing visual notations in software engineering. *IEEE Transactions on Software Engineering*, 35(6):756–779, 2009. doi:10.1109/TSE.2009.67.

[15] M. Chen et al. Evaluating large language models trained on code. arXiv:2107.03374, 2021.

[16] S. Peng, E. Kalliamvakou, P. Cihon, and M. Demirer. The impact of AI on developer productivity: evidence from GitHub Copilot. arXiv:2302.06590, 2023.

[17] A. Sarkar, A. D. Gordon, C. Negreanu, C. Poelitz, S. Srinivasa Ragavan, and B. Zorn. What is it like to program with artificial intelligence? In *Proceedings of the 33rd Annual Conference of the Psychology of Programming Interest Group (PPIG 2022)*, 2022. arXiv:2208.06213.

[18] J. Kodosky. LabVIEW. *Proceedings of the ACM on Programming Languages*, 4(HOPL):78:1–78:54, 2020. doi:10.1145/3386328.

[19] M. Resnick, J. Maloney, A. Monroy-Hernández, N. Rusk, E. Eastmond, K. Brennan, A. Millner, E. Rosenbaum, J. Silver, B. Silverman, and Y. Kafai. Scratch: programming for all. *Communications of the ACM*, 52(11):60–67, 2009. doi:10.1145/1592761.1592779.

[20] P. T. Cox, F. R. Giles, and T. Pietrzykowski. Prograph: a step towards liberating programming from textual conditioning. In *Proceedings of the 1989 IEEE Workshop on Visual Languages*, pages 150–156. IEEE, 1989. doi:10.1109/WVL.1989.77057.

[21] C. Lattner and V. Adve. LLVM: a compilation framework for lifelong program analysis and transformation. In *Proceedings of the International Symposium on Code Generation and Optimization (CGO 2004)*, pages 75–86. IEEE, 2004. doi:10.1109/CGO.2004.1281665.
