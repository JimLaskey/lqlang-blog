+++
date = '2026-12-23T14:00:00-04:00'
draft = false
title = 'Say It, Draw It, Wire It: A Weather Station in LQ'
author = 'Jim Laskey'
tags = ["programming", "dataflow", "languages", "visual-programming", "programming-languages", "graphics", "natural-language", "dialects", "howto"]
+++

Here is a weather station. It reads a week of weather from a file and shows it a day at a time, on eight instruments. The arrow keys or a click choose the day.

<figure style="text-align: center;">
    <img alt="A dark instrument board showing Thursday: a thermometer at 13.5 degrees, a humidity dial at 88 per cent, a brass barometer at 998 hectopascals, a wind vane pointing south, a wind dial at 38 kilometres an hour, a rain gauge with 17 millimetres, a chart of the week's highs with Thursday lit in amber, and a plate reading Thursday, Rain, 9.5 to 13.5 degrees, pressure falling, dew point 11.5 degrees" width="100%" src="/blog/images/weather-station-board.png">
    <figcaption>Thursday was wet</figcaption>
</figure>

Two earlier posts looked at ways to write a node. In [Dialects](/blog/dialects/), a node was a sentence. In [See the Graphics in Your Code](/blog/light-bulb/), a node was a picture. This program uses both, along with ordinary LQ, often in the same diagram.

## Three Kinds of Node, One Diagram

This is the method that draws the whole board:

<figure style="text-align: center;">
    <img alt="LQ diagram of the graphic station: the call week() and the input day are wired to two pills, pick the chosen day's reading, and the pressure the day before, or the same on the first day. The pills are wired to two nodes drawn as rows of instruments. A third picture, a dark panel, stands alone" width="100%" src="/blog/images/weather-station-diagram.png">
    <figcaption>the graphic <code>station</code></figcaption>
</figure>

There are three kinds of node here:

- **LQ.** `week()` is a method call. It returns the week's readings.
- **Natural language.** The two pills are **natural nodes**. Each says in English what it does: *pick the chosen day's reading*, and *the pressure the day before, or the same on the first day*.
- **Graphics.** The dark panel is the wall. The other two pictures are the top and bottom rows of instruments, drawn as what they make.

They are wired together like any other nodes. A sentence has typed inputs and outputs, so the reading it picks flows straight into the instruments that show it. Nothing special happens where one kind meets another.

## Saying It

The method `week` reads the file. It is two sentences long:

<figure style="text-align: center;">
    <img alt="LQ diagram of the method week: a pill, read the lines of the weather file, without its heading, wired to a second pill, make a reading from each line, wired to the output" width="58%" style="margin: 0 auto;" src="/blog/images/weather-station-week.png">
    <figcaption>the method <code>week</code></figcaption>
</figure>

The slanted terminals on the second pill are the same ones any LQ node uses for iteration. The sentence describes what to do with one line, and the node does it for every line.

This is a good place for a sentence. Splitting a line at its commas and turning the pieces into numbers takes about a dozen nodes, and none of them says anything about weather.

## Behind the Sentence

The compiler doesn't read English. Every natural node carries a **body**, an ordinary LQ diagram that does what the sentence says, and the body is what gets compiled. The canvas shows the sentence, and the body stays out of sight until you ask for it with **Show Resolution**.

Here is the sentence behind *pressure falling* on the board, and its body:

<figure style="text-align: center;">
    <img alt="LQ diagram of the method trend: two inputs wired to the pill, say whether the pressure is rising, falling or steady, wired to the output" width="75%" style="margin: 0 auto;" src="/blog/images/weather-station-trend.png">
    <img alt="LQ diagram of the pill's body: now - was, wired to change >= 2.0 and change <= -2.0, both wired to a guard that answers rising, falling or steady" width="70%" style="margin: 0 auto;" src="/blog/images/weather-station-trend-body.png">
    <figcaption>the method <code>trend</code>, and the body of its sentence</figcaption>
</figure>

Normally the IDE writes the body for you, by asking Claude when you save. In this example the bodies were written by hand. The program can't tell the difference: either way the body is LQ, saved in the file, and building it never calls a model.

The body also answers a question the sentence leaves open. How much of a change counts as *rising*? Here, two hectopascals. If that matters to you, look at the body before you rely on the sentence, then put the number in the sentence or in a test. The weather station has a test for this one.

## Drawing It

The chart of the week's highs mixes all three kinds even more closely:

<figure style="text-align: center;">
    <img alt="LQ diagram of the graphic weekChart: the inputs highs, names and day; the nodes length(highs), 0..count and max(v, m); the pill, amber for the chosen day's pillar and steel grey for the others; and three pictures, an empty shelf, seven pillars with the fourth in amber, and the names of the days" width="100%" src="/blog/images/weather-station-chart.png">
    <figcaption>the graphic <code>weekChart</code></figcaption>
</figure>

- **LQ** does the arithmetic. It counts the days, numbers them, and finds the highest high.
- **A sentence** chooses the colours: *amber for the chosen day's pillar and steel grey for the others*.
- **Pictures** show the result: the shelf, the pillars and the names of the days.

Follow the wire from the sentence to the pillars, and there is the amber one. You can read the rule and see what it does in the same diagram.

The pictures can show Thursday because the project gives this graphic some sample values to be drawn with. Without them, the IDE would have no highs to draw until the program ran.

## Which One, When?

The weather station has eleven sentences among its nodes. It could have had none, or more. The choice is made node by node, and these are the rules of thumb I would take from it:

- **Wire it** when the expression is already clear. `max(v, m)` doesn't need a sentence.
- **Say it** when the reason matters more than the steps. *How full a 25 millimetre rain gauge is today* is easier to follow than the division and the clamp behind it.
- **Draw it** when the result is something to look at. A barometer is better seen than described.

You aren't locked in. Copy a sentence's body, paste it into the method, and you have ordinary nodes to edit.

Mixing languages in one program usually means files, bindings and glue. Here it is one diagram, one set of types and one compiler. Each part of the program is written in whichever form says it best.
