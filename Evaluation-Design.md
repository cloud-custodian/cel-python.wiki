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

The alternative is to leave things (mostly) as they are, and define a `result()` function.
This function maps Python exceptions to `CELEvalError` objects. 
It will have the implementation details of the `@eval_error` decorator and th `Evaluator.function_eval()` method.
This is a proxy for a future `Result` monad.  

The newly-renamed `result()` function has two use cases:

- It wraps Python operations; the `@eval_error` decorator uses it.

- It can then be used by the `Transpiler` class around exposed, native Python operations.  