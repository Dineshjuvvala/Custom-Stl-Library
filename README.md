# Own STL Containers

A  C++ project that implements a dynamic array and builds stack and queue adapters on top of it.

## Objective

Practice templates, dynamic memory management, and common container operations by implementing simplified STL-style containers.

## Features

- `Myvector<T>` supports dynamic growth, indexed access, insertion, erasure, resizing, iteration pointers, and copy operations.
- `MyStack<T>` provides stack operations backed by `Myvector<T>`.
- `MyQueue<T>` provides queue operations backed by `Myvector<T>`.
- The sample program demonstrates queue insertion, access, size, and removal.

## Technologies

- C++ (templates and standard I/O)
- GNU-compatible C++ compiler

## Requirements

A C++ compiler with C++11 support or later, such as `g++`.

## Architecture

`Myvector<T>` owns a dynamically allocated array. `MyStack<T>` and `MyQueue<T>` each contain a vector and expose a smaller interface. `main.c++` exercises the queue.

## Working Principle

The vector starts with capacity 2 and doubles its capacity when full. Stack operations use the end of the vector. Queue removal erases index 0, shifting later elements left.

## Folder Structure

```text
C++ Project/OWN_STL/
├── header.h   # Myvector<T>
├── stack.h    # MyStack<T>
├── queue.h    # MyQueue<T>
├── main.c++   # Queue demonstration
└── README.md  # Repository overview (this file is at project root)
```

## Compile and Run

From the repository root:

```sh
g++ -std=c++11 "C++ Project/OWN_STL/main.c++" -o own_stl
./own_stl
```

## Sample Output

```text
Front: 10
Back : 30
Size : 3

After Pop
Front: 20
Back : 30
Size : 2
```

## Author

Dinesh
