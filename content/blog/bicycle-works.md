+++
date = '2026-12-10T15:30:00-04:00'
draft = false
title = 'LQ Graphics Coda: A Picture Is Worth a Thousand Words'
author = 'Jim Laskey'
tags = ["programming", "dataflow", "languages", "visual-programming", "programming-languages", "graphics", "howto"]
+++

In [See the Graphics in Your Code](/blog/light-bulb/), graphic nodes drew a light bulb as a light bulb. That works because a graphic *is* a picture. But what about the rest of a program, the methods that sort, count and add up? They can be pictures too.

Here is the `main` method of a small company that makes bicycles:

<figure style="text-align: center;">
    <img alt="LQ diagram of main drawn with icons: Sales, a shop front, wired to Purchasing, a shopping cart, and to Packing, a cardboard box; Purchasing wired to Workshop, a factory, then Inspection, a magnifying glass with a tick, then Packing; Packing wired to Delivery, a truck, and Billing, an invoice; Billing and Purchasing wired to Accounts, stacks of coins" width="45%" style="display: inline-block; vertical-align: top;" src="/blog/images/bicycle-works-main.png">
    <img alt="The same diagram as text: sales, purchasing(orders), workshop(parts), inspection(built), packing(orders, good), delivery(parcels), billing(parcels) and accounts(income, parts), wired the same way" width="45%" style="display: inline-block; vertical-align: top;" src="/blog/images/bicycle-works-main-text.png">
    <figcaption><code>main</code> with icons, and the same <code>main</code> without them</figcaption>
</figure>

You can read the left one without knowing any LQ. Orders come in at the shop. Purchasing buys the parts and the workshop builds the bicycles. Inspection checks them, packing boxes them, and the truck takes them away. Billing sends the invoices, and the money ends up in the accounts, along with what the parts cost.

The right one is the same program. Nothing about it changed except how it is drawn.

## An Icon for a Method

None of these steps draw anything. `inspection` takes a list of serial numbers and returns the ones that pass. `billing` adds up what is owed. They are ordinary methods, and each has been given an **icon**.

An icon is one of the project's graphics. Give a method an icon, and every call of that method is drawn as that picture on the canvas. The terminals and wires stay where they always are, and the program runs as it did before. Only the drawing changes.

To give a method an icon, choose **Icon ▸** from the method's menu in the methods list, or use the **Icon** pop-up in the Details tab. Pick any graphic in the project, or choose **New Icon…** to start a new graphic named for the method and open it in the Picture tab to draw.

## Drawing the Icons

The icons in BicycleWorks are graphics like any other, and they live in a space of their own, `Pictures`. Here is the shop:

<figure style="text-align: center;">
    <img alt="LQ diagram of the graphic shop: the text Sales and a pale red colour wired into a card, drawn as a rounded card labelled Sales, then its layers: a cream wall, a brown door, a blue window, a red awning and its pale stripes" width="100%" src="/blog/images/bicycle-works-shop.png">
    <figcaption>the graphic <code>shop</code>: a card, then a wall, a door, a window and an awning</figcaption>
</figure>

An icon replaces the method's text, so the method's name isn't shown. If you want the name seen, draw it into the picture. Every step here does that the same way, with a shared graphic called `card`. It takes two inputs, the words and a tint, and draws a rounded card with the words along the bottom. The shop passes *Sales* and a pale red. The cart passes *Purchasing* and an orange. Each icon then draws its own few shapes on top.

Because `card` gives every icon the same size, `main` lays out evenly. Its nodes are pinned in place so that no wire crosses another or runs behind a card.

## Behind the Picture

Open any step and you are back to ordinary code. Here is `inspection`:

<figure style="text-align: center;">
    <img alt="LQ diagram of inspection: n % 7 != 0 applied to each serial number, and compress(passed, built) keeping those that pass, with the note: A bicycle whose number divides by seven fails, and stays behind" width="80%" style="margin: 0 auto;" src="/blog/images/bicycle-works-inspection.png">
    <figcaption>the method <code>inspection</code>, behind the magnifying glass</figcaption>
</figure>

A bicycle whose serial number divides by seven fails and stays behind. This week the workshop built twelve bicycles, numbered 1001 to 1012, and two of them failed. The program is a console program, and this is what it prints:

```
Delivered
  Harbour Cycles: [1002, 1003, 1004]
  Ana Reyes: [1005]
  City Couriers: [1006, 1007, 1009, 1010]
  Hill Street Hire: [1011, 1012]
Income 6400
Parts  3600
Profit 2800
```

Nothing in the output is a picture. The pictures are for the people who read the code.

## Visual Cues

A diagram already shows how a program fits together. What it doesn't show at a glance is what each part is *for*. A name like `purchasing(orders)` tells you, if you stop to read it. A shopping cart tells you before you have read anything.

That matters most at the top of a program, where a reader is deciding where to look next. An icon is a signpost: this step handles money, this one ships things, this one checks the work. Open the step to see how it does it.

Use icons where they help. Not every method needs one, and a diagram full of pictures can be as hard to read as one full of text. But for the handful of steps that say what a program does, a picture really can be worth a thousand words.
