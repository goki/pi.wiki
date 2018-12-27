**Welcome to the GoPi wiki!**

This wiki contains docs for using the GoPi Interactive Parser and applying it to new languages.

The [README](https://github.com/goki/pi/blob/master/README.md) file provides an overview of the overall strategy and approach -- the wiki has more of the details.

See the [Go Doc](http://godoc.org/github.com/goki/pi) for API docs.

**Lexing:**
* [[Lexer Rules]] -- how lexer rules work

**PassTwo:**
* [[PassTwo]] -- second pass that does [[Nesting Depth]] computation, and [[EOS Detection]]

**Parsing:**
* [[Parser Rules]] -- how parser rules work
* [[Parser Actions]] -- actions that can be performed for rules
* [[Parser Ast]] -- Abstract Syntax Tree output
* [[Parser Symbols]] -- Symbol maps output
* [[Parser Types]] -- Type output

**Languages:**
* [[FileState]] -- master state record for a given file
* [[Langs]] -- general language support
* [[Cache]] -- how parse state is cached
* [[Go]] -- details about Go-specific processing
