# Quantum & Lambda LaTeX bundle

This repository contains a LaTeX bundle that provides support for typesetting quantum computing concepts and lambda calculus notation. It includes custom commands, environments, and symbols to facilitate the writing of documents in these fields.

## Features

- Custom commands for quantum gates, states, and operations.
- Coecke notations for categorical quantum mechanics.
- Lambda calculus symbols and environments.
- Compatibility with popular LaTeX packages.

## Usage
To use the Quantum & Lambda LaTeX bundle in your document, include the following line in the preamble of your LaTeX file:

```latex
\usepackage{zxcoecke}
\usepackage{lambda}
\usepackage{math}
```

lambda & zxcoecke are independent packages, so you can use either or both as needed.
but math is a dependency for both.

All is not optimal yet, so please report any issues you encounter.
Any contributions to improve the packages are welcome!
In particular, Coeckes commands that take operators are not optimal because they take coeckesOp as input instead of just names. This is due to Dagger.
For now, it's a bit ugly, but I'm working on the next version :)
