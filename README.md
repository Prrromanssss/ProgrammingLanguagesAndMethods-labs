# ProgrammingLanguagesAndMethods-labs

Laboratory works for the programming languages and methods course at BMSTU. The first half is in Java, the second one in C++.

## Java

| Folder | Topic |
| --- | --- |
| `lab2` | Immutable polygon with shift and rotation |
| `lab2a` | Universe of particles and gravity between them |
| `lab3`, `lab3_2` | Sorting 3D vectors with `Comparable` |
| `lab4` | Iterator over pairs of fractions whose product is 1 |
| `lab4_2` | Iterator over the LCM of every subset |
| `lab5` | Stream API and `Optional`: bits in a sequence of numbers |
| `lab5_2` | Stream API and `Optional`: circles around a set of points |
| `lab6` | Swing app that draws a circular sector |
| `letuchka1` | Inheritance |
| `letuchka3` | Recursive descent parser |

## C++

| Folder | Topic |
| --- | --- |
| `lab7`, `lab7_2` | Queue classes, copy constructor and assignment |
| `lab8` | Directed graph template: adjacency matrix or lists |
| `lab9` | Operator overloading for a sorted sequence |
| `lab10_1` | Iterator over a balanced bracket string |
| `lab10_2` | Iterator over words in a string |
| `lab12_1` | `std::filesystem`: collects headers from Markdown files |
| `lab12_2` | `std::filesystem` and regex: counts red elements in `.dot` files |

`Documents` and `DotDocuments` hold test data for `lab12_1` and `lab12_2`.

## Run

Run everything from the repository root.

Java:

```
javac lab2/*.java
java lab2.Test
```

C++:

```
g++ -std=c++17 lab7/*.cpp -o main
./main
```
