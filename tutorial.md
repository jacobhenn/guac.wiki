# the stack

at the core of `guac` is the _stack_. the stack is a last-in first-out collection of _expressions_. the stack is displayed with the bottom (farthest) expression leftmost and the top (closest) expression rightmost.

## basic input

type in some digits. they should appear in the _input field_. if you hit `enter` or `space`, it will push that number to the stack. `backspace` works as expected, but not the arrow keys. there's a lot more you can input, but that's enough for now.

## unary operations

_unary_ operations pop a single expression from the top of the stack, do something with it, and push back the result. an example is _reciprocal_, by default bound to the `` ` `` (backtick) key. push `34`, then press backtick. it should turn into `1/34`.

## binary operations 

_binary_ operations take two expressions from the stack, combine them in some way, and push them back. an example is _add_, by default bound to `+`. push 5, then push 3, then press `+`. they should turn into `8`.

## dup, swap, and drop

- `tab`: duplicate the top of the stack.
- `right`: swap the top two items of the stack.
- `d`: remove the top of the stack.

## implicit push

if there is a valid input in the input field, it is treated by math operations as the top of the stack. type `78`, but don't push it to the stack. then press backtick, and your input should be pushed as `1/78`. this works with binary operations too, try it!

this doesn't work for all stack operations, though. for example, _swap_ will not swap a number out of the input.

## other operations

run `guac keys`, or look at the [readme](https://github.com/jacobhenn/guac#readme) for a list of keys and what they do. all math operations will be on that list.

# exact & approximate

by default, most expressions are displayed *exactly*; for example, two divided by five is displayed as `2/5` instead of `0.4`. press the `;` (semicolon) key to toggle an expression between exact and *approximate* display modes.

*NOTE: approximating more complicated expressions like `sqrt(8/3)` is temporarily not possible. it will be in v0.2.0.*

# advanced input

## radix point

the `.` (dot) key may be pressed during input to separate the integer and fractional parts of the inputted number. try typing `123.45`!

## e-notation

type `e` during input to use [e-notation](https://en.wikipedia.org/wiki/Scientific_notation#E_notation). in e-notation mode, the `-` (minus) key will negate the exponent instead of performing the `subtract` operation.

## radices

see [radices](https://github.com/jacobhenn/guac/wiki/radices).

# selection

by default, the input field is selected. it is possible to select other expressions on the stack. use the `h` and `l` keys to select left and right respectively. when a stack item other than the input is selected, it acts like the top of the stack. for example, push `45`, `78`, and `19`. press `h` twice to select `78`, and then press backtick. it should turn into `1/78`.

- `<` and `>` move the selected expression.
- `a` jumps back to the input field.