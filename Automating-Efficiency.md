API Invoking

What might not be evident is that writing a good _INVOKE_ requires coding a [register allocator]. Otherwise, just using registers in the wrong order will cause a collision. Parameter evaluation order is hidden from the user - is it left-to-right, or right-to-left. Once features like address calculation and nesting are included the efficient solution is writing a compiler. There is a simple solution though - like for 32-bit Windows, push all the parameters on the stack; and then move to registers at the end. This is one of the cases where less is more, imho.

[register allocator](url=https://en.wikipedia.org/wiki/Register_allocation)