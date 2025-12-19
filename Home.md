[Markdown](https://daringfireball.net/projects/markdown/) is a lightweight text formatting language that lets you write readable plain text and convert it into formatted documents (like HTML) using simple symbols for headings, lists, links, and emphasis.

**Enbrea.MdBuilder** is a .NET library for programmatically generating [GitHub Flavored Markdown (GFM)](https://github.github.com/gfm/) using a fluent, strongly typed API. Instead of concatenating strings, you build Markdown documents using composable blocks and containers.

## Features

+ Targets .NET 8+
+ GitHub Flavored Markdown output
+ Fluent builder API via extension methods
+ Container-based block model
+ Supports selected [Python Markdown / PyMdown extensions](https://facelessuser.github.io/pymdown-extensions/):
    + Admonitions
    + Definition Lists
    + Details blocks
    + Caret blocks

## Typical Use Cases

+ README and documentation generators
+ Static site generators
+ CI/CD reports
+ Exporting structured data as Markdown

## Getting started

Installation:

``` bash
dotnet add package Enbrea.MdBuilder
```

Minimal Example:

``` csharp
using Enbrea.MdBuilder;

var mdBuilder = new MarkdownBuilder();

mdBuilder.AppendHeading(1, "Hello Markdown");
mdBuilder.AppendParagraph("This document was generated with Enbrea.MdBuilder.");

string markdown = mdBuilder.ToString();
```
