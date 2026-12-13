# Sylabus CPP

<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" alt="C++" width="72" />
  &nbsp;&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/vscode/vscode-original.svg" alt="Visual Studio Code" width="72" />
  &nbsp;&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/neovim/neovim-original.svg" alt="Neovim" width="72" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Language-C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++ badge" />
  <img src="https://img.shields.io/badge/Editor-VS%20Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white" alt="VS Code badge" />
  <img src="https://img.shields.io/badge/Editor-Neovim-57A143?style=for-the-badge&logo=neovim&logoColor=white" alt="Neovim badge" />
</p>

This repository holds a collection of C++ exercises, from the most basic material up to slightly more challenging small exercises. It works well as study notes, an assignment archive, and a personal syllabus for understanding the C++ programming flow step by step.

## Material Overview

| Level | Material | Example Files |
| --- | --- | --- |
| 01 | C++ basics, `cout`, `cin`, variables, data types | `nabil.cpp`, `dimas.cpp`, `TEST VSCODE.cpp` |
| 02 | Operators, arithmetic, and simple calculations | `luas segitiga.cpp`, `luas permukaan kubus.cpp`, `kalkulator trustech.cpp` |
| 03 | Branching with `if`, `else`, and conditional logic | `lampu merah.cpp`, `ganjil genap nabil.cpp`, `NIP PNS.cpp` |
| 04 | `for`, `while`, and `do while` loops | `while.cpp`, `4 LOOPING WHILE.cpp`, `DO WHILE TOTAL BELANJA BUKU.cpp` |
| 05 | Patterns and nested loop exercises | `looping pola.cpp`, `LOOPING SEGITA & PERSEGI FOR.cpp` |
| 06 | Arrays, vectors, and simple data processing | `basic array.cpp`, `array1dimensi.cpp`, `VECTOR & LIST (looping foreach).cpp` |
| 07 | File handling | `nyoba fstream.cpp`, `nama.txt` |
| 08 | Classes, constructors, and OOP basics | `class + constructor.cpp` |
| 09 | Mini projects and experiments | `game ular.cpp`, `beep.cpp`, `shutdown.cpp` |

## How to Run

Make sure a C++ compiler is installed. On Windows you can use MinGW, MSYS2, or the compiler bundled with Visual Studio. On Linux/WSL you can use `g++`.

Example of compiling a single file:

```bash
g++ "luas segitiga.cpp" -o luas-segitiga
./luas-segitiga
```

For filenames containing spaces, always use quotes:

```bash
g++ "VECTOR & LIST (looping foreach).cpp" -o vector-list
./vector-list
```

Some files use Windows-specific libraries such as `conio.h` or the `system("cls")` command, so they are better run on Windows or need adjusting if run on Linux/WSL.

## Suggested Learning Order

1. Understand the structure of a C++ program: `#include`, `using namespace std`, `int main()`, and `return`.
2. Practice input and output with `cin` and `cout`.
3. Master variables, data types, arithmetic operators, and comparison operators.
4. Move on to branching: `if`, `else if`, `else`, and logical operators.
5. Learn loops: `for`, `while`, and `do while`.
6. Practice nested loops by building number or star patterns.
7. Learn arrays and vectors for storing many pieces of data.
8. Start learning functions so your code stays tidy and doesn't grow too long.
9. Learn file handling with `fstream`.
10. Move on to OOP basics: `class`, objects, constructors, methods, and access modifiers.
11. Build simple mini projects such as a calculator, parking system, student data, or console game.

## Project Development Ideas

- Rename files for consistency, for example `01-dasar-input-output.cpp`.
- Split files into material folders such as `01-dasar`, `02-percabangan`, and `03-looping`.
- Add a short comment to each file explaining the exercise's goal.
- Create new exercise files for functions, pointers, structs, inheritance, and exception handling.
- Avoid rude sample text so the repository is comfortable for anyone to read.

## Possible Future Structure

```text
sylabus-cpp/
├── 01-dasar/
├── 02-percabangan/
├── 03-looping/
├── 04-array-vector/
├── 05-file-handling/
├── 06-oop/
├── mini-project/
└── README.md
```

## Recommended Tools

| Tool | Function |
| --- | --- |
| C++ | Main programming language |
| g++ | Compiler for running C++ programs |
| Visual Studio Code | Lightweight editor with many extensions |
| Neovim | Terminal editor for practicing a fast workflow |
| Git | Version control for keeping a history of changes |
| GitHub | Place to publish and document the project |

Useful VS Code extensions:

- C/C++ from Microsoft
- Code Runner
- Error Lens
- CMake Tools, if you later take on larger C++ projects

## C++ Learning Resources

Start with the most beginner-friendly sources, then move up to more complete references:

1. [Programiz - C++ Programming](https://www.programiz.com/cpp-programming)  
   Great for beginners thanks to concise explanations and plenty of basic examples.

2. [W3Schools - C++ Tutorial](https://www.w3schools.com/cpp/)  
   Good for learning basic syntax, short exercises, and quick review.

3. [LearnCpp](https://www.learncpp.com/)  
   One of the most complete and well-structured C++ learning sources, from basics to advanced concepts.

4. [cplusplus.com](https://cplusplus.com/doc/tutorial/)  
   Useful as a tutorial and a reference for the C++ standard library.

5. [cppreference](https://en.cppreference.com/w/)  
   The reference-documentation style source for the C++ standard library. Good to use once you're comfortable reading technical documentation.

6. [The Cherno - C++ YouTube Playlist](https://www.youtube.com/@TheCherno)  
   Great for understanding C++ concepts visually with practical explanations.

7. [freeCodeCamp - C++ Course](https://www.freecodecamp.org/news/tag/cpp/)  
   An extra source for learning through articles and long-form courses.

## Learning Goals

After finishing this syllabus, these are the minimum targets you can reach:

- You can write a simple console program.
- You can use branching and loops to solve problems.
- You can store and process lots of data with arrays or vectors.
- You can read from and write to simple files.
- You can understand the basics of classes and objects.
- You can build a tidy C++ mini project and explain it again.

---

> Learning C++ is gradual. What matters isn't memorizing every syntax at once, but practicing often, understanding the program flow, and daring to fix errors one by one.
