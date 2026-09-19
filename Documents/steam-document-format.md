I have this concept of a STEAM file format from earlier work that is not part of this solution. STEAM stands for Simple Text Embedding Advanced Markup that I invented.

A STEAM file is an ordinary text file containing additional formatting directives. The proposed extension is `.steam`.

Each STEAM directive takes a single line prefixed with a period. Here is an example:

```
.Style=Special
.Attribute="Offset=40","Length=11","FontStyle=B"
.Attribute="Offset=113","Length=7","BackColor=Yellow"
This is a memo. This memo is written as "rich-text" using Optimax TMaxFormattedMemo component for Delphi 7. It's awesome!!!!
This is a Normal paragraph.
```

A STEAM directive applies to the next text paragraph only, or - if applicable - to the entire document from the point of directive onwards. 

A `.Style` directive applies a style to the paragraph. Other formatting directives override the style defaults. `Offset` denotes the zero-based start of the text run where the formatting applies.

A text line not preceded by any directive is simply a paragraph in the default `Normal` style.

Soft line breaks are LF without the CR and they are honored by tools processing STEAM files.

This file format was not fully specified. It lacks, for example, the ability to embed images. There is no spec for links, etc.

The rationale behind this format is that it is human-readable and editable, it is easy to extract raw text from it, yet it is capable of encoding rich text format information.

