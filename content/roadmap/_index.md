+++
title = 'Roadmap'
description = 'Designed, written down, and not built yet.'
hideAuthor = true
hideMeta = true
+++

Everything on this page is a written proposal, not a shipped feature.
What runs today is on [Why LQ](/why-lq/).

## Native machine learning

LQ already trains a one-neuron model in pure LQ, with the gradient
written by hand ([HelloTensor](/why-lq/#hellotensor-tensorflows-hello-world-in-pure-lq-today)).
The proposal takes the calculus off the author:

- A `gradient` construct: automatic differentiation of LQ's own graph,
  done by the compiler.
- Milestones, in order:
  1. HelloTensor with no hand-written gradient
  2. XOR (a 2-4-1 network with tanh)
  3. Iris (softmax, data from CSV)
  4. MNIST (784-128-10)
- A training library written in LQ.

## Linux and Windows

LQ runs on macOS today.  The plan for Linux and Windows is to wrap the
browser IDE in a shell app.

## More dialects

Natural language is the first [dialect](/why-lq/#dialects-say-it-in-english-compile-it-as-lq),
but the idea is general: any notation that can be translated into LQ can
be a node.  Candidates include SQL translated directly without a model,
regular expressions, notations from other fields such as mathematics or
music, and fragments of other programming languages.
