Closure is bundled together with its lexical environment.

Function along with its lexical scope forms a closure

`function x() {
    const a = 7;
    function y(){
        console.log(a);
    }
    return y;
}

const z = x();
z();`

Here, function y with its lexical environment is returned.

Uses of closures:
- Module Design Pattern
- Currying
- Functions like once
- memoize
- maintaining state in async world
- setTimeouts
- Iterators
- and many more...