+++
date = '2026-12-10T06:00:00-04:00'
draft = false
title = 'See the Graphics in Your Code'
author = 'Jim Laskey'
tags = ["programming", "dataflow", "languages", "visual-programming", "programming-languages", "graphics", "howto"]
+++

Here is a small program: a light bulb and two buttons. Press **On** and the bulb lights. Press **Off** and it goes dark.

<figure style="text-align: center;">
    <img alt="The running program with the bulb off: a grey bulb above an Off and an On button" width="38%" style="display: inline-block;" src="/blog/images/light-bulb-run-off.png">
    <img alt="The running program with the bulb on: a glowing yellow bulb above the same buttons" width="38%" style="display: inline-block;" src="/blog/images/light-bulb-run-on.png">
    <figcaption>the program, off and on</figcaption>
</figure>

And here is the method that decides which bulb to show:

<figure style="text-align: center;">
    <img alt="LQ diagram of the method bulb: a node drawn as a lit bulb and a node drawn as an unlit bulb, both wired to if(lit, {on}, {off}), which is wired to the output" width="100%" src="/blog/images/light-bulb-choice.png">
    <figcaption>the method <code>bulb</code></figcaption>
</figure>

Those bulbs are not illustrations added to the diagram. They are **graphic nodes**, part of the program, and the IDE draws each one as the picture it makes. If `lit` is true, show this one. Otherwise, show that one.

In a text language, a drawing is a list of coordinates and colours, and you run the program to find out what it looks like. In LQ, you look at the code.

## An Object Made of Sheets

A graphic node calls a **graphic**: a method that is a picture. Open the lit bulb, `bulbOn`, and you find its parts:

<figure style="text-align: center;">
    <img alt="LQ diagram of the graphic bulbOn: a yellow glow, the yellow glass with the glassShape method wired to it, an orange filament, and a metal cap, each drawn as its picture" width="80%" style="margin: 0 auto;" src="/blog/images/light-bulb-on-pictures.png">
    <figcaption>the graphic <code>bulbOn</code>: glow, glass, wire and cap</figcaption>
</figure>

Each part is a layer. They are painted in order: the glow, then the glass, then the wire, then the cap. There is no output to wire up and no window to pass around. Every view that nothing else reads is a layer of the picture.

So where are the numbers? Choose **View ▸ Nodes as Pictures** to turn the pictures off, and the same graphic shows what it is made of:

<figure style="text-align: center;">
    <img alt="The same graphic with pictures off: property sheets for a ShadowV and two PathVs, listing radius, blur, colour, path, width, height, fill and dy, and a call of cap" width="100%" src="/blog/images/light-bulb-on-sheets.png">
    <figcaption>the same graphic, as sheets</figcaption>
</figure>

These are **property sheets**. A sheet names the kind of object at the top, then gives one property per row. The glow is a `ShadowV` with a radius, a blur and a colour. The glass is a `PathV` filled with a `Radial` gradient, pale in the middle and golden at the edge. A sheet lists only the properties that matter, and everything else keeps its default.

A row can hold an expression as well as a number. The glass's `path` is `outline`, a value wired in from the method `glassShape`. The unlit bulb uses the same method, so both bulbs have the same glass.

The last layer, `cap`, isn't a sheet. It is a call to another graphic, the metal screw, made of four boxes. Both bulbs use that too. Graphics are built from graphics, the way methods are built from methods.

## Pictures That Know Their Inputs

The buttons are a graphic as well. `key` draws a rounded box with a word on it, and takes the word as an input:

<figure style="text-align: center;">
    <img alt="LQ diagram of the method buttons: the text Off wired to a node drawn as an Off button, and On wired to a node drawn as an On button, each made Tappable with the action turn(false) or turn(true), and placed side by side by HStack" width="90%" style="margin: 0 auto;" src="/blog/images/light-bulb-buttons.png">
    <figcaption>the method <code>buttons</code></figcaption>
</figure>

Both buttons call the same graphic, yet one says *Off* and the other says *On*. The IDE draws each call with the values it can see wired to it. A value that is known only when the program runs can't be shown this way, so the graphic is drawn with its defaults instead.

The rest reads straight down. `Tappable` pairs each button with what it does, `turn(false)` or `turn(true)`, and `HStack` sets the two side by side. `turn` sets `lit`, the program's one piece of state.

## Drawing Instead of Typing

You don't have to type the sheets.

- **The palette** has a Graphics section. Drag out a disc, a box, some words or an image, and you have a sheet with its properties filled in.
- **The Details tab** shows the selected sheet as a form, with number fields, switches and colour wells.
- **The Picture tab** draws the whole graphic. Drag a layer to move it, or drag its handle to resize it, and the sheet's rows are rewritten to match.
- **Paste an SVG** from a drawing program, and it arrives as sheets.

Whichever you use, the result is the same: sheets in your program that you can read, change and wire.

## What You See Is What Runs

The pictures on the canvas aren't icons that someone chose. The compiler makes them by building each graphic and painting it with the same runtime your program uses. Change the glass from gold to green, and the node turns green, along with every node that uses it.

A diagram already shows how a program fits together. With graphic nodes, it also shows what the program draws.
