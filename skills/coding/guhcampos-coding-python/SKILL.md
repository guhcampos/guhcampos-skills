---
date created: 2026-09-04 14:37:36
date modified: 2026-11-03 13:27:36
date-created: 2026-11-03 09:54:45
date-modified: 2026-11-07 11:14:52
description: Use for writing code in Python.
metadata:
  author: Gustavo Campos
  version: 1.2.0
name: guhcampos-coding-python
tags: [tech/coding, tech/ai/agent-skill, tech/software/python]
---

# COMMON CODE: PYTHON

## CODE STYLE

- **Always** use Type Hints.
- **Don't** create `__init__.py` files unless you need module initialization code.
- **Don't** import from `__future__` a feature supported by the version of Python you are using.
- Lines **should** be shorter than 120 characters.

## DOCUMENTATION

Use the [Pandas Docstring Format](https://pandas.pydata.org/docs/development/contributing_docstring.html):

```python
def add(num1, num2):
    """
    Add up two integer numbers.

    This function simply wraps the ``+`` operator, and does not
    do anything interesting, except for illustrating what
    the docstring of a very simple function looks like.

    Parameters
    ----------
    num1 : int
        First number to add.
    num2 : int
        Second number to add.

    Returns
    -------
    int
        The sum of ``num1`` and ``num2``.

    return num1 + num2
```

- `Parameters` and `Returns` might be omitted from trivial functions.

## COMPATIBILITY

- Code **should** be POSIX compatible.
