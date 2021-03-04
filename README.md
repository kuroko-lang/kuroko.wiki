_Draft new README for 1.1 release._

**Kuroko** is a dynamic, bytecode-compiled programming language and a [dialect](#python-differences) of Python. The syntax features indentation-driven blocks, familiar keywords, and explicit variable declaration with block scoping. The runtime interpreter includes a tracing garbage collector, multithreading support without a global lock, and support for single-step debugging and bytecode disassembly. The full interpreter and compiler can be built on Unix-like platforms to a shared library of around 500K and is easy to embed and extend with a [clean C API](https://kuroko-lang.github.io/docs/embedding.html) and limited set of dependencies. Kuroko has been successfully built for a wide range of targets, including Linux, [ToaruOS](https://github.com/klange/toaruos), WebAssembly, macOS (including M1 ARM devices), and Windows (with mingw64).

## Python Differences

Kuroko aims for wide compatibility with Python 3.x and supports most syntax features and a growing collection of standard library functions. The most notable difference between Kuroko and standard Python is explicit variable declaration and the use of the `let` keyword. Many Python snippets can be ported to Kuroko with only the addition of declaration statements. Some syntax features remain unimplemented, however, primarily due to limitations in Kuroko's compiler - multiple assignment targets are not valid outside of a `let` statement, tuples require parentheses, and star expansion (`*args`) is valid only in the context of a function argument list.

### Async/Await

As of writing, Kuroko does not support the `async`/`await` keywords.

### Inheritance

As of writing, Kuroko only provides _single inheritance_. When porting from Python, mix-in classes may need to be redesigned.

### Double-underscore Differences

While most uses of double-underscore method and attribute names remain the same in Kuroko, some differences exist.

#### Iterables

Kuroko iterables do not use the `__next__()` method, but rather are called normally. This allows iteration objects to be implemented as simple functions. If you are porting code which has a different use of `__call__()` than `__next__()` it will likely be necessary to change the implementation. Kuroko also doesn't have a `StopIteration` exception; iterators return themselves to signal they are exhausted (if you need an iterator to return itself, consider boxing it in a tuple).

#### Attributes

Kuroko uses the name `__getattr__` as a method on instances and classes taking one parameter with the string representation of the attribute name to be accessed. As of writing, no similar method is provided for setting or deleting attributes.

#### Indexing / Subscripting

Collections in Kuroko use the names `__get__`, `__set__`, and `__delitem__` as methods taking the index/key value as a parameter (as well as the value to assign, in the case of `__set__`). Slice subscripts use the names `__getslice__`, `__setslice__` and `__delslice__` and are expected to perform wrap-around on indices where appropriate.