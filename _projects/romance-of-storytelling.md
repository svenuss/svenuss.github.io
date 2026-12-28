---
title: "The Romance of Storytelling on Paper"
slug: romance-of-storytelling
order: 4
featured: true
company: New Mexico Highlands University
role: M.A. Field Project
domain: Physical Computing · Interactive Print
year: "2016"
accent: "#E2725B"
tags: Physical Computing, Printed Electronics, Arduino, Book Arts
cover: "/assets/images/storytelling-exhibit.jpg"
summary: Built an illustrated book that responds to its reader. Thermochromic ink
  on the pages changes transparency when heated by conductive thread circuits
  behind the paper, revealing and hiding parts of the illustrations during the
  story.
---

## The Premise

Reading a printed book is a personal experience. The reader builds the world of the story in their own imagination, page by page. Digital readers store the same words, and the experience is thinner for it.

This project asked a simple question. What would a book on paper look like if the illustrations could change while you read? If turning a corner of the page revealed something that was hidden a moment before?

## The Project

The answer is an illustrated, responsive book built with printed electronics. The illustrations are printed and colored with thermochromic ink, a smart ink that changes transparency at a set temperature. Conductive material placed behind each page works as a heating element. When current runs through it, the ink above it warms and turns transparent, and the image changes in front of the reader.

An Arduino Uno controls the current that triggers the ink. The whole system lives inside the physical book. There is no screen and no app.

## Finding the Heating Element

The core engineering problem was heating ink on paper safely and precisely. Every candidate material was tested against the same relationship, P = V²/R, derived from Ohm's law. The formula gives the power a material will generate as heat for a given voltage and resistance, and it decided the type and size of each material tested.

Materials tested:

- Blow dryer, as a direct external heat source
- Silver ink pen
- Copper tape
- Conductive paint
- Graphite paste
- Conductive thread

![Copper tape traces tested as a heating element](/assets/images/storytelling-copper-tape.jpg)

Conductive thread performed best. It could be glued behind the page in the exact shape of the illustration, it heated evenly, and it stayed flexible inside a bound book. Transistors control the heat in the final circuit, adapted from a circuit published by the E-Textile Summer Camp 2013. The illustrations were revised and retraced so the ink sits directly over the thread traces, and copper tape connects the thread to the circuit.

![Conductive thread traced behind an illustration](/assets/images/storytelling-thread.jpg)

## Building the Book

The form of the book was part of the research. I learned bookmaking end to end, printing the pages, folding them, and binding the finished book by hand. The heat control circuit sits in a box built from glued bond paper, bound together with the pages of the book, so the electronics are part of the object and not an attachment to it.

## The Result

The finished book carries its title and illustrations in thermochromic ink. When the circuit runs, the ink changes transparency and parts of the images appear and disappear. The work was exhibited as an installation of framed pages, with the pages activated by heat in front of visitors.

![The finished book exhibited as framed pages](/assets/images/storytelling-installation.jpg)

## Applications and Future Prospects

The clearest application is fiction. In a text heavy novel, an image that changes color, or reveals and hides an element of the story as a page turns, gives the reader a glanceable visual effect that supports the text and leads into the next page. The effect adds to the story and does not pull attention away from it the way a screen does.

The conductive thread in this build is a prototype material. The same traces can be printed in conductive ink at micro millimeter scale, invisible to the reader, which makes the approach viable for produced books rather than one handmade copy.

## Context

MArt 697 Field Project, M.A. in Media Arts and Digital Technology, New Mexico Highlands University, 2016. Committee: Angela Meron, Kerry Loewen, Todd Christensen, and Dr. Gil Gallegos.
