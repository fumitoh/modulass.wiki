The rules for determining which global variables should be transformed into instance variables.

Any global variable that:
- is referenced in a function, and
  - is defined at the module level by an assignment operation, or
  - is not defined at the module level and not a builtin name either.

There can be a global variable such that it is referenced in a function but is not defined at the module level by an assignment operation.
Such a variable can either be
- Defined at the module level by one of the import statments, or
- Defined in a function definition by a `global` keyword, or
- Builtin names that are not redefined by assignment at the module level.


Inside functions that are defined directly in its module

- Global names, except for
  - Builtin names unless they are reassigned at the module level.
  - Module names that are imported at the module level unless they are reassigned at the module level.
