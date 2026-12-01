+++
title = 'LQ'
description = 'A visual dataflow language, compiled to native code.'

[[cards]]
title = 'Why LQ'
text = 'Parallelism without threads, GPU kernels without a second language, and an AI story built on the graph itself.'
url = 'why-lq/'

[[cards]]
title = 'Learn'
text = 'Install LQ, run your first program, then take the guided tour from nodes to dialects.'
url = 'learn/'

[[cards]]
title = 'Docs'
text = 'The user manual, the language specification, and the tools: lqc, the IDEs, and WebAssembly.'
url = 'docs/'

[[cards]]
title = 'Examples'
text = 'Small, complete programs that show each idea at work.'
url = 'examples/'

[[cards]]
title = 'Roadmap'
text = 'What is designed but not yet built, kept separate from what runs today.'
url = 'roadmap/'

[[cards]]
title = 'Talks & Papers'
text = 'The longer argument for diagrammatic programming.'
url = 'talks/'
+++

An LQ program is a diagram.  Each node is one operation, and connections
carry values between them.  There is no separate source text to keep in
step with the picture: the diagram is what the compiler reads, and the
compiler, `lqc`, turns it into a native executable through LLVM.

<div class="lq-diagram"><img src="/images/examples/hello-world.svg" width="188" height="146" alt="LQ diagram: a string literal, Hello, World!, connected to println"></div>

*Every ML framework draws you a dataflow graph.  LQ is one.*
