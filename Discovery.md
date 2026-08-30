# Introduction

The "Harmonic Rhythm Analyzer" is a software tool designed to analyze and visualize the harmonic rhythm of compositions. 
It aims to provide musicians, composers, and music theorists with insights into the rhythmic structure of harmonies 
within a piece of music.

## Usage

When a new composition is created, the user inputs the harmonic rhythm information as a
DSL. The software transforms this into the visual representation using staves, slashes, Roman numerals,
and other musical symbols.

The user may also choose the key or mode of the composition to see the harmony as chords.

# Architecture

# UI Design

## Fonts

* [Noto](https://fonts.google.com/noto/specimen/Noto+Music?preview.script=Latn) is a global font collection that contains symbols for the modern, Byzantine and Greek musical notations. It has 579 glyphs.
* [Campania](https://github.com/MarcSabatella/Campania) is a font for Roman numeral analysis.
* [MusAnalysis](https://www.notationcentral.com/product/musanalysis/) is a font for Roman numeral analysis, referred 
  by numerous Dorico users who wish to engrave the numerals in their sheet music.

## JavaScript libraries

The rendering of the staves and music symbols will depend on the selection of a library. 
The contenders are listed on the page [Popular Repos on Music](./Popular-repos-on-music.md).

# Back-end