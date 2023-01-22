Javascript is a loosely typed language. it does not attach its variable to the type.

it is not a good practice to explicitly put a = undefined;

Scope in javascript is directly related to lexical environment.

whenever execution context is created its lexical environment is also created. Lexical environment of local memory along with lexical environment of its parent's memory (lexical environment means parent's memory space).

lexical environment = local memory + ref. to lexical environment of lexical parent.

Global EC's lexical environment is null.

Scope chain: it is the chain of the lexical environment at the parent references.

