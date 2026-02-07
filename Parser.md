### Parser inside the Rocket.chat

While digging into the Rocket.Chat codebase, I found that all message parsing logic lives inside the `packages/message-parser` folder. This package is responsible for converting raw message text into a structured `AST (Abstract Syntax Tree)`, which is later used by the UI to render formatting like bold, italic, emojis, etc.


**At a high level, this is how I understand the flow:**
```
Raw text  →  Parser  →  AST  →  UI rendering
```

Here, the parser part is handled using PeggyJS.


***
`packages/message-parser/src/grammar.pegjs`

This file defines the grammar rules using PeggyJS. It describes how the parser should recognise patterns in text, such as:

*  *italic*
*  **bold**
* emoji, etc...

The grammar does two main things:

1. Matches patterns in the input text 
(for example, text surrounded by *)
2. Calls JavaScript actions when a pattern matches

Those JavaScript actions are what actually build the AST.

Like example:

`*hello*`

The grammar matches:

* `* → start`
* `hello → content`
* `* → end`

When this pattern matches, it calls a helper function to create a BOLD AST node.

**Note (current understanding)**
I haven’t fully studied how PeggyJS works internally yet. For now, my focus is on understanding:

* how the grammar rules are written, and
* how they call helper functions to construct the AST

Once this part is clear, I can then dig deeper into how PeggyJS handles parsing internally.