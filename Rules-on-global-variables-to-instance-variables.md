The rules to determin global variables to be transformed to instance variables

Any global variable that:
- is referenced in a function, and
- is defined at the module level by an assignment operation.

There can be a global variable such that it is referenced in a function but is not defined at the module level by an assignment operation.

Such a variable can either be
- Defined at the module level by one of the import statments,
- Defined in a function definition by a `global` keyword, or
- Not defined. 


Inside functions that are defined directly in its module

- Global names, except for
  - Builtin names unless they are reassigned at the module level.
  - Module names that are imported at the module level unless they are reassigned at the module level.
