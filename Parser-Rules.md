See the `cmd/pie` graphical editor and existing example Pie project in `langs/golang/go.pip` for a full set of parser rules for parsing Go.  You should always start any new project by copying the closest existing example -- all programming languages share many common elements.

The `.pig` grammar output file summarizes all the parser rules for a given language, and is the best way to get an overview of the overall structure.  It isn't quite in standard BNF but more a JSON-esque version thereof.

The core of each Rule is the `Rule` field, which is a sequence of either names of other rules or literal tokens to match.  The essential idea is that you are specifying the sequence of input that this rule matches.

* Tokens must be surrounded by regular single quotes `' '`.  Keywords are: `'key:keyword'`.

* Each Rule name must be unique throughout entire grammar.  There is a global RuleMap that has all the rule names that is used for quick lookup.  Any rule can refer to any other rule, including children etc.

* Rules with Children just iterate over the children and attempt to match any of them, *in order*.  Except for one special case, a rule should *either* have Children *or* a specific `Rule` it matches, but not both.

* To keep things better organized, we use top-level groups such as `TypeRules` `FuncRules` etc to organize all the rules relevant to a given category.  These top-level groups are never used in other rules, and would be nonsensical.

* The first top-level group is special: it is typically called `File` and contains the *entire* set of rules that can match at the top-level of a file -- only these rules are iterated over to process anything when the parser is called.  The parser is called repeatedly until it reaches the end of the file, or it stops making any progress, and so these File rules must handle anything that can be found at the top level.  This also includes when the parser is called on a single line from a file -- typically this requires a statement-level rule, even in languages such as Go that do not allow generic statements at the top-level.

* For a top-level function, for example, the entire function will be processed by a single top-level rule, which will grab the overall depth-delimited scope for that function, and then progressively chop that large chunk of text into smaller and smaller elements (statements typically).  Likewise, an `if` statement encompasses the entire `if`, including any and all `else`, `else if` clauses, etc.

* A large amount of work is done by the `ExprRules`, which handle any kind of expression -- this is where a lot of complexity and power of the language happens.  The top-level entry point is typically `Expr` which then decomposes into `BinaryExpr` and `UnaryExpr` (using child aliases for greater clarity)


