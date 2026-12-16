*This project has been created as part of the 42 curriculum by bkaras-g.*

# C++ Module 03

## Description

Fourth module of the C++ series at 42. A family of small robots introduces inheritance, up to a class that inherits from two parents sharing the same base.

**What it covers:** inheritance, order of constructor and destructor calls, multiple inheritance, the diamond problem, virtual inheritance.

| Exercise | Program | What it does |
|---|---|---|
| `ex00` | `clappy_trappy.exe` | `ClapTrap`, the base robot: it attacks, takes damage and repairs itself. |
| `ex01` | `scavy_trappy.exe` | `ScavTrap` inherits from `ClapTrap` and adds a gate keeper mode. |
| `ex02` | `fraggy_trappy.exe` | `FragTrap`, another child of `ClapTrap`, asks for high fives. |
| `ex03` | `shine_on_your_crazy_DiamondTrap.exe` | `DiamondTrap` inherits from both `ScavTrap` and `FragTrap` with a single shared `ClapTrap`. |

Exercises 01 to 03 reuse the classes of the previous folders, so keep the whole repository together.

## Instructions

You need a C++ compiler and `make`. Each exercise has its own folder and its own `Makefile`, and compiles with `-Wall -Wextra -Werror` in C++98.

```bash
git clone https://github.com/Komorebi-32/cpp03.git
cd cpp03/ex00
make
```

`make clean` removes the object files, `make fclean` also removes the program, and `make re` rebuilds everything.

### Examples

```console
$ ./shine_on_your_crazy_DiamondTrap.exe
--- DIAMONDTRAP CONSTRUCTION TESTS ---
ClapTrap subject constructor called
ScavTrap subject constructor called.
FragTrap subject constructor called.
DiamondTrap subject constructor called
...
```

## Resources

- [ISO C++ FAQ: basics of inheritance](https://isocpp.org/wiki/faq/basics-of-inheritance)
- [ISO C++ FAQ: multiple and virtual inheritance](https://isocpp.org/wiki/faq/multiple-inheritance)
- [Subject of the module](en.subject.cpp03.pdf) (PDF)

### How AI was used

This README was drafted with Claude (Anthropic) from the source code and the subject.

<!-- TODO (bkaras-g): the 42 subject asks how AI was used, for which tasks and which parts. Complete this section before merging. -->
