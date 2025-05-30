The `evaluation` module has vaguely monad-like processing. 
It might make sense to advance this to proper monad processing.
A `Result` monad might be a better design than a `Result` type which is a `celpy.celtypes.Value | CELEvalError | celpy.celtypes.CELType`.

See Chapter 13 of [Functional Python Programming](https://www.packtpub.com/en-us/product/functional-python-programming-3rd-edition-9781803232577).

The results of CEL expressions are a PyMonad `Either`. 
The Right branch is a proper `Value | CELType`. The Left branch is a `CELEvalError`. 
Using an `Either` instance would clarify processing, and reduce the need for some of the `isinstance()` overheads.
 
For example, this can simplify the CEL `&&` and `||` operators. 
If there are two Right branches, the operator is applied to these values.
If there's one Right branch, this value is the result. 
Otherwise, there are two Left branches, and one of these is returned. 

Further, we can consider pushing the operation of mapping a Python exception to a `CELEvalError` object out of the `Evaluator` class. 
This could be refactored down into the methods of various `celtypes` type definitions. 
This would require wrapping many methods with the `@eval_error` decorator.
The implementations would be `__add__ = eval_error(class.__add__)` to wrap the superclass method with a decorator.
(A metaclass could automate this.)

Introducing this monad may also reduce the need for the `function_eval()` and `method_eval()` methods of the `Evaluation` class.

## Interim Solution 1

One alternative is to leave things (mostly) as they are, and define a version of `eval()` called `result()`.
This function evaluates a string, mapping Python exceptions to `CELEvalError` objects. 
It will behave somewhat like the `@eval_error` decorator and the `Evaluator.function_eval()` method.
This is a proxy for a future `Result` monad.

This newly-renamed `result()` function can be used by the `Transpiler` class around exposed, native Python operations.

This is complicated by the fact that there would be nested `result("some_string")` functions.
Consider `result("result('logical_or('result(\"true\")', 'result(\"42 // 0\")')")`.
The nested quotes become a bit of a problem for making sure the whole thing parses properly.

This can be worked around, by emitting a `result()`-based sub-expressions as separate named strings.

```python
e_1 = "42 // 0"
e_1r = "result(e_1)"
e_2 = "true"
e_2r = "result(e_2)"
e_3 = "logical_or(e_1r, e_2r)"
CEL = "result(e_3)"
```

This means the overall CEL expression becomes a sequence of statements, culminating in one that sets the `CEL` variable with the result.

This is required for the commutative short-circuit operations and any macros that silently absorb exceptions.

## Interim Solution 2

Revise the `celtypes` package to raise `CELEvalError` exceptions instead of native Python exceptions.
This is a potentially profound API change for any application using or extending the `celtypes` classes.
It's also much more useful, since the native Python operators -- when applied to celtypes class instances -- would properly raise `CELEvalError` without the need for an additional `@eval_error` decoration.