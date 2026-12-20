# Fillit

A **Tetris solver** in C: given a list of tetriminos, it finds the **smallest possible square** that fits all of them, using backtracking. Duo project at 42 School.

## Installation

```sh
git clone https://github.com/jsauron/Fillit.git
cd Fillit
make
```

## Usage

The input file contains up to 26 tetriminos, each on a 4×4 grid, separated by an empty line:

```
...#
...#
...#
...#

....
....
....
####
```

```sh
./fillit pieces.txt
```

Each piece is printed with its own letter:

```
ABBBB.
ACCCEE
AFFCEE
A.FFGG
```

## Authors

- [Jeanne Sauron](https://github.com/jsauron)
- tsisadag
