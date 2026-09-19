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

Here is a more complete example of STEAM markup:

```
.Style="Heading 1"
.Attribute="Offset=8","Length=17","FontColor=Yellow","FontSize=18","FontName=Arial Black"
.Attribute="Offset=25","Length=1","FontColor=Yellow"
Optimax TMaxFormattedMemo™
.Style=Normal
.Attribute="Offset=56","Length=17","FontColor=Navy","FontSize=11","FontStyle=B","FontName=Lucida Console"
.Attribute="Offset=97","Length=34","FontStyle=B"
This document describes the capabilities of the Optimax TMaxFormattedMemo component, part of the Advanced Editor Toolbox for Delphi product. 
Please, excuse horrible formatting, but it is meant to visually and practically illustrate the capabilities of the editor component rather than just describing them with words.
.Style="Heading 2"
How to Use This Document
.Style=Normal
.Attribute="Offset=92","Length=17","FontStyle=BI"
.Attribute="Offset=133","Length=10","FontStyle=I"
.Attribute="Offset=147","Length=10","FontStyle=I"
.Attribute="Offset=330","Length=17","FontStyle=BU"
.Object="Offset=209","Type=TTextVariableRef","ID=MiddleInitial"
The best way to experience this document is by loading it into an editor program based on a TMaxFormattedMemo component. You can use TestEditor or TestViewer to view this document in all its glory. Loading it  into Notepad will illustrate the native text storage format (called STEAM, Simple Text Embedding Advanced Markup) that TMaxFormattedMemo uses natively, but it will not help you to understand the power of the editor component itself, as much...
.Style="Heading 2"
Style Support
.Style=Normal
.Attribute="Offset=0","Length=17","FontColor=Navy","FontSize=11","FontName=Lucida Console"
TMaxFormattedMemo supports named paragraph styles. Each paragraph has a designated style, which determines the default formatting for the paragraph.
.Style=Code
.Attribute="Offset=70","Length=6","FontStyle=B"
This paragraph, for example, is rendered using a different style than Normal (Normal is the default).
.Style=Quote
.Attribute="Offset=0","Length=128","FontColor=Red"
This paragraph illustrates the use of indentation. A style definition may include left- and right-indentation for the paragraph.
.Style=Normal
.Attribute="Offset=78","Length=5","FontStyle=UI"
.Attribute="Offset=150","Length=4","FontStyle=UI"
.Attribute="Offset=282","Length=6","FontStyle=UI"
.Object="Offset=387","Type=TTextVariableRef","ID=MiddleInitial"
Also notice how spacing between paragraphs can be defined for each style. The Quote style above has no additional "Before" spacing defined, while the Code style that precedes it, has zero "After" spacing. This setting results in both paragraphs being squeezed tightly together. The Normal style in this sample document has both non-zero "Before" (top-margin) and "After" (bottom-margin) paragraph spacing (margins).

.Attribute="Offset=34","Length=9","FontStyle=UI"
The next paragraph's style is the Heading 1 style, that (in conjunction with this application's style sheet) happens to define a dark (navy blue) background. This background can either be confined to the TextArea of the editor (the portion of the editor's client area where you can edit text), or it may spill-over to the user-defined margins, depending on the setting of the ViewOptions property.
.Style="Heading 1"
Formatting Support
.Style=Normal
.Attribute="Offset=147","Length=4","FontStyle=B"
.Attribute="Offset=153","Length=9","FontStyle=U"
.Attribute="Offset=164","Length=6","FontStyle=I"
.Attribute="Offset=176","Length=9","FontStyle=S"
Each paragraph may further contain arbitrary formatting, that overrides the default style formatting. This includes font style attributes, such as Bold, Underline, Italic, and StrikeOut.
.Attribute="Offset=54","Length=1","FontColor=Fuchsia","FontSize=14","FontStyle=B","FontName=Arial"
.Attribute="Offset=55","Length=1","FontColor=Aqua","FontSize=14","FontStyle=B","FontName=Arial"
.Attribute="Offset=56","Length=1","FontColor=Red","FontSize=14","FontStyle=B","FontName=Arial"
.Attribute="Offset=57","Length=1","FontColor=Lime","FontSize=14","FontStyle=B","FontName=Arial"
.Attribute="Offset=58","Length=1","FontColor=Blue","FontSize=14","FontStyle=B","FontName=Arial"
.Attribute="Offset=65","Length=10","BackColor=Yellow"
.Attribute="Offset=76","Length=14","BackColor=$00FFFF80"
.Attribute="Offset=96","Length=1","FontColor=WindowText","FontSize=8","FontName=Arial"
.Attribute="Offset=97","Length=1","FontColor=WindowText","FontSize=14","FontName=Arial"
.Attribute="Offset=98","Length=1","FontColor=WindowText","FontSize=20","FontName=Arial"
.Attribute="Offset=99","Length=1","FontColor=WindowText","FontSize=36","FontName=Arial"
.Attribute="Offset=109","Length=4","FontColor=WindowText","FontCharset=0","FontSize=24","FontName=Arial Black"
.Attribute="Offset=113","Length=4","FontColor=Gray","FontCharset=0","FontSize=24","FontStyle=B","FontName=Verdana"
This also includes other font properties, such as its color, its background (highlighting), the size and the typeface of the font.
.Attribute="Offset=31","Length=108","BackColor=Navy","FontColor=Yellow"
Take a look at this paragraph. The background of some of its text has been set to the same color as the default selection color: Navy Blue. Yet, when you select it, you will clearly see the boundaries of the selection.
.Style="Heading 2"
.Object="Offset=9","Type=TTextVariableRef","ID=Object"
Embedded  Objects
.Style=Normal
.Attribute="Offset=0","Length=17","FontColor=Red","FontSize=11","FontName=Lucida Console"
.Attribute="Offset=32","Length=16","BackColor=$0080FFFF"
.Attribute="Offset=155","Length=69","FontStyle=U"
.Object="Offset=105","Type=TTextVariableRef","ID=FirstName"
.Object="Offset=112","Type=TTextVariableRef","ID=LastName"
.Object="Offset=119","Type=TTextVariableRef","ID=City"
.Object="Offset=122","Type=TTextVariableRef","ID=State"
TMaxFormattedMemo also supports embedded objects. For example, you can insert mail-merge fields, such as , and , and ,  into the editor's text stream. Just drag one of the items from the list on the left into the editor.
.Attribute="Offset=92","Length=164","FontStyle=I"
.Attribute="Offset=285","Length=69","FontStyle=U"
The objects embedded in the text stream are virtual, in the sense that they are owner-drawn. This means that the editor does not attempt to display every object type your application may be using. It delegates this responsibility to the client application. As a consequence, there are no limits to what kinds of objects may be embedded in the text stream. It's all up to the application to define the appearance of each object. The editor will correctly position and manage the embedded object, but it will resort to an event to have the application paint the object, when needed.
.Style="Heading 2"
Rich Text Formatting
.Style=Normal
.Attribute="Offset=14","Length=10","FontStyle=B"
.Object="Offset=45","Type=TTextVariableRef","ID=DateDay"
The rich text formatting capabilities of the TMaxFormattedMemo editor match and in some cases exceed those of the native Windows multiline Rich Edit control. 
You can control any avaialble font attributes, including the character set: 
.Attribute="Offset=0","Length=14","FontColor=Red","FontCharset=204","FontSize=12","FontStyle=B","FontName=Arial"
.Attribute="Offset=14","Length=7","FontColor=Red","FontCharset=204","FontSize=12","FontName=Arial"
.Attribute="Offset=21","Length=14","FontColor=Red","FontCharset=204","FontSize=12","FontStyle=B","FontName=Arial"
Çäðàâñòâóéòå, äàâàéòå ïîçíàêîìéìñÿ!
The different languages and character sets can be mixed in one and the same document, even in one and the same paragraph!
.Attribute="Offset=19","Length=19","FontStyle=UI"
On the other hand, TMax Formatted Memo provides capabilities simply not present in any other editor control.
What's more, the editor component is open-ended. It provides you with the ability to enhance the display and editing process, to support additional objects and formatting elements not even conceived at the time the editor was designed. 
.Attribute="Offset=1","Length=38","BackColor=Yellow"
.Attribute="Offset=262","Length=4","FontStyle=I"
.Attribute="Offset=266","Length=11","FontStyle=UI"
.Attribute="Offset=277","Length=16","FontStyle=I"
You may introduce your own object types to be embedded in the text. These objects are lightweight TObjects rather than the 400-pound gorillas of an OLE object. Note that with very little coding, you can still support embedding of OLE objects inside the editor — if, and only if, you need them!
The editor supports hard (forced) line breaks within paragraphs.
Like the ones preceding, and following this sentence.
Press Shift-Enter  to force a line break, without creating a new paragraph.
.Style="Heading 2"
WYSIWYG?
.Style=Normal
.Attribute="Offset=21","Length=3","BackColor=Yellow","FontColor=Red","FontStyle=B"
.Attribute="Offset=58","Length=29","FontStyle=B"
.Attribute="Offset=87","Length=14","BackColor=Yellow","FontStyle=BUI"
.Attribute="Offset=150","Length=21","FontStyle=U"
TMaxFormattedMemo is not a WYSIWYG editor in the sense of What You See Is What You Get When You Print. As a matter of fact, the memo component itself does not print at all! 
.Attribute="Offset=183","Length=4","FontColor=Blue","FontStyle=B"
.Attribute="Offset=192","Length=3","FontColor=Blue","FontStyle=B"
.Attribute="Offset=200","Length=3","FontColor=Blue","FontStyle=B"
.Object="Offset=9","Type=TTextVariableRef","ID=LastName"
There is  another component that allows you to take the contents of a TMaxFormattedMemo and render it for the printer. There is yet another component that allows you to render it to HTML, or PDF, or RTF, or... The possibilities are endless. The key is that generating output in each of these formats gives you the opportunity to apply the style-sheet suitable for that format. After all, what looks good in 1200 dpi. print, may not look good at all on a 96 dpi. display in a Web browser. The power of TMaxFormattedMemo is that it does not tie you into a particular format.
.Attribute="Offset=36","Length=22","FontStyle=BU"
.Attribute="Offset=160","Length=27","FontStyle=B"
And yes, it is possible to create a WYSIWYG word processor with this component, if that's what you desire. On the other hand, you may provide the user with the optimal editing environment for the display he or she may be using, while retaining the freedom to generate a variety of formats and styles for different output targets.
.Style="Heading 1"
File Format
.Style=Normal
.Attribute="Offset=49","Length=17","FontColor=WindowText","FontCharset=0","FontSize=12","FontName=Traveling _Typewriter"
The RichPad editor shows off the capabilities of TMaxFormattedMemo. It saves its files in a format called STEAM: Simple Text Embedding Advanced Markup.
```