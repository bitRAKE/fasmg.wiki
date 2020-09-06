Encountering and resolving errors is a large part of programming. We can reduce the occurrences of errors by familiarization with the environment and languages being used to solve a problem. Simply put - read the manual. Yet, sometimes errors don't seem to make sense and we must dig deeper. Hopefully, this list will provide alternate perspectives when this happens.


["unexpected instruction" when instruction is defined](#unexpected-instruction-when-instruction-is-defined)


...more...


### "variable term used where not expected.":
### "unexpected instruction" when instruction is defined:

Often encountered when the order of operations doesn't create the instruction until after it's needed. In a complex hierarchy, this can happen easily when reorganizing code.

### "values not comparable":

Symbolic values can have several layers of metadata composed of multiple elements. Wrapping a _relativeto_ condition around a comparison can filter out values that are not compatible. For example, if a label is not simply a value and we don't know the structure of the elements/metadata. We could compare with other labels in the same namespace but error on other labels.

