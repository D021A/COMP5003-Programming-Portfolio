COMP5003 Programming Portfolio

This repository contains a Python-based programming portfolio developed for the COMP5003 module. The portfolio demonstrates the implementation of core algorithms from first principles, the application of selected software design patterns, automated testing, and integration within a graphical user interface (GUI).

The emphasis of this project is on correctness, clarity, and understanding of fundamental programming concepts rather than optimisation or production-level performance.

Project Overview

The portfolio brings together a collection of algorithms that illustrate different problem-solving techniques, including recursion, iteration, dynamic programming, divide-and-conquer strategies, and manual data processing. Selected algorithms (Fibonacci, Merge Sort, Shuffle) are integrated into a Tkinter-based graphical user interface to allow interactive execution.

The codebase is structured to separate algorithm logic, user interface components, and testing, supporting modularity, maintainability, and clear reasoning about program behaviour.

Features

RSA encryption and decryption implemented from first principles

Comparison-based sorting algorithms (selection sort and bubble sort)

Divide-and-conquer sorting using merge sort

Recursive and dynamic programming algorithms (factorial and Fibonacci)

Statistical computations using manual iteration (largest, smallest, mean, median, quartiles)

Dynamic programming string analysis (palindromic substrings)

Procedural random shuffling using the Fisher–Yates algorithm

- Tkinter-based graphical user interface with multiple tabs (Fibonacci, Merge Sort, Shuffle)

Automated unit testing of algorithm logic

Application of software design patterns (Factory, Strategy, Facade)

Repository Structure

algorithms/
Contains pure algorithm implementations written from first principles. These modules are independent of the GUI and designed for direct testing and reuse.

gui/
Contains the graphical user interface implemented using Tkinter. Selected algorithms are presented in dedicated tabs.

patterns/
Contains implementations of selected software design patterns used to structure and coordinate algorithm execution.

tests/
Contains unit tests that verify the correctness of algorithm implementations.

main.py
Entry point for launching the graphical user interface.

Running the Application

Ensure Python 3 is installed on your system. From the project root directory, run:

python main.py


This will launch the Tkinter-based graphical user interface, allowing algorithms to be selected and executed interactively.

Testing

This project uses Python’s built-in unittest framework to verify the correctness of algorithm implementations independently from the graphical user interface.

Test Coverage

Unit tests are provided for selected algorithms, including:

Fibonacci algorithm

Base cases (e.g. n = 0, n = 1)

Typical input values

Error handling for invalid (negative) input

Merge Sort algorithm

Unsorted input

Already sorted input

Duplicate values

General correctness of sorting behaviour

Tests focus on algorithm logic rather than GUI behaviour to ensure reliability and repeatability.

Running the Tests

From the project root directory, run:

python3 -m unittest discover -s tests -p "test_*.py"


If all tests pass, the output will confirm that the algorithms behave as expected.

GUI components are not directly unit-tested, as they primarily manage user interaction and presentation. Instead, they rely on the tested algorithm modules contained in the algorithms/ directory.

Design Decisions

Algorithms are implemented as pure functions within the algorithms/ directory to allow independent testing and reuse.

Sorting and statistical operations are  implemented explicitly rather than relying on Python’s built-in utilities, in order to demonstrate understanding of underlying logic.

The GUI is organised into separate tabs to maintain a clear separation of concerns and improve readability.

Software design patterns are used where appropriate to manage complexity and provide clear interfaces between components.

Testing is applied to algorithm logic rather than GUI code to keep tests fast, deterministic, and platform-independent.

Reflection

Developing this portfolio required implementing a range of algorithms from first principles, which helped deepen my understanding of how different problem-solving approaches affect clarity, performance, and structure. Writing iterative dynamic programming for the Fibonacci sequence and a recursive solution for factorial highlighted the trade-offs between recursion depth, stack usage, and iterative constant-space solutions.

Implementing selection sort and bubble sort alongside divide-and-conquer merge sort reinforced the contrast between simple comparison-based approaches with quadratic time complexity and more efficient logarithmic-depth strategies. While merge sort provides better asymptotic performance, the simpler algorithms offered greater transparency and were easier to reason about step by step.

Manual implementation of statistical functions and dynamic programming for palindromic substring analysis emphasised the importance of clear state definition, input validation, and explicit iteration. Integrating these algorithms into a Tkinter-based GUI required careful separation between computation and presentation logic.

Unit testing played an important role in validating correctness, particularly for recursive and divide-and-conquer algorithms where errors can be subtle. The use of software design patterns such as Factory, Strategy, and Facade helped structure the codebase and provided consistent interfaces for algorithm execution. Overall, the project consolidated core programming concepts into a cohesive and assessable artefact.

Academic Integrity

All algorithms in this portfolio were implemented manually from first principles for educational purposes. The project is intended to demonstrate understanding of fundamental programming techniques in line with Level 4 undergraduate expectations.
