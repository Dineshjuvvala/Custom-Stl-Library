# Own STL Containers: Interview Preparation

## Project summary

This project is a small C++ implementation of a dynamic array and two adapters, a stack and a queue. The implementation is in header files because the classes are templates. The only executable demonstration is in `main.c++`, which pushes three integers into `MyQueue<int>`, prints its endpoints and size, removes the first element, and prints the resulting state.

## Architecture

```text
main.c++
  └── MyQueue<int> (queue.h)
        └── Myvector<int> (header.h)

MyStack<T> (stack.h)
  └── Myvector<T> (header.h)
```

`Myvector<T>` owns a `T*` buffer, a logical size, and a capacity. Both adapters use composition: they hold a `Myvector<T>` and translate their public operations into vector operations. `main.c++` includes the headers and exercises only the queue. The stack is implemented but not used in the sample.

## Important files

### `C++ Project/OWN_STL/header.h`

Defines `Myvector<T>`. Its private state is `current_size`, `current_capacity`, and `arr`. Construction initializes size to zero, capacity to two, and allocates an array. The destructor releases that array. The private `reallocate(int)` allocates a replacement buffer, copies the live elements, deletes the old buffer, and updates capacity.

Public operations include:

- `pushback`: grows when full, stores at the logical end, and increments size.
- `popback`: decrements size if it is nonzero.
- `size`, `capacity`, and `empty`: report container state.
- `operator[]`: checks bounds and throws `out_of_range` for an invalid index.
- `front` and `back`: return references to the first and last elements.
- `clear`: sets logical size to zero.
- `reserve`: reallocates only when requested capacity exceeds current capacity.
- `resize`: shrinks by changing size, or grows and value-initializes new slots with `T()`.
- Copy constructor and copy assignment: allocate separate storage and copy live elements. Assignment handles self-assignment.
- `insert`: shifts elements right and inserts at a valid index, growing if needed.
- `erase`: shifts later elements left for a valid index.
- `at`: attempts checked access, but prints an error and exits the process rather than throwing.
- `begin` and `end`: return pointers to the start and one past the final live element.
- `swap`: swaps the buffers, sizes, and capacities.
- `display`: prints live elements.

### `C++ Project/OWN_STL/stack.h`

Defines `MyStack<T>`, backed by `Myvector<T>`. `push` calls `pushback`, `pop` calls `popback`, and `top` returns `back`. `empty` and `size` forward to the vector. This is a LIFO interface: the most recently pushed item is at the end and is removed first.

### `C++ Project/OWN_STL/queue.h`

Defines `MyQueue<T>`, also backed by `Myvector<T>`. `push` appends. `pop` calls `erase(0)`, so the earliest item is removed. `front` and `back` return the first and last values. `empty` and `size` forward to the vector. This gives FIFO behavior, with the cost that removal shifts all remaining elements.

### `C++ Project/OWN_STL/main.c++`

Creates `MyQueue<int>`, pushes `10`, `20`, and `30`, prints front/back/size, pops once, and prints those values again. There is no input loop or menu; the demonstration is fixed in the source.

## Execution flow

1. `main` constructs an empty `MyQueue<int>`.
2. The queue's vector constructs a buffer with capacity 2 and size 0.
3. `push(10)` and `push(20)` fill the initial allocation.
4. `push(30)` detects a full vector. `reallocate` doubles capacity to 4 and copies the two live values. The new value is then appended.
5. The first queries return `10`, `30`, and `3`.
6. `pop()` erases index 0. The implementation shifts `20` and `30` left and decrements size.
7. The second queries return `20`, `30`, and `2`.
8. The queue and its contained vector are destroyed at the end of `main`, freeing the buffer.

## Data structures and complexity

`Myvector<T>` is a contiguous dynamic array. Indexing and endpoint lookup are constant time. Appending is amortized constant time because capacity doubles, although a growth operation copies all live elements and takes linear time. Insertion and erasure can shift elements and take linear time in the number of elements moved. In particular, `MyQueue::pop()` is O(n) because it erases the first vector element. `MyStack::push/pop/top` are constant time in the ordinary case; `push` can be O(n) when it reallocates.

## Concepts demonstrated

- Class templates let a container work with different element types.
- Dynamic allocation and `delete[]` manage the backing array.
- Encapsulation keeps storage details private.
- Composition lets adapters reuse the vector implementation.
- References from accessors allow callers to inspect or modify stored elements.
- Copy construction and copy assignment implement deep copying for the raw owning pointer.
- Capacity is allocated storage; size is the number of live logical elements.
- Amortized analysis explains why repeated append operations are efficient despite occasional reallocations.

## Debugging and code review notes

When investigating a failure, check the logical size and capacity before and after each operation, and inspect whether the buffer is reallocated before writes. For `insert` and `erase`, trace the shift loop with a short array such as `[a,b,c]`. For ownership problems, test copying a vector and changing either copy, then consider self-assignment and destruction.

Several edge cases are not guarded consistently in the current implementation:

- `front`, `back`, and stack `top` have no empty-container check. Using them on an empty container accesses outside its logical contents.
- `resize` accepts a negative size; that can leave an invalid negative logical size.
- `at` terminates the whole process with `exit(1)` on bad input, while `operator[]` throws. The two checked-access APIs have inconsistent error behavior.
- `operator[]` relies on `out_of_range` being declared, but the header does not explicitly include `<stdexcept>`; relying on transitive includes is fragile.
- The raw pointer-owning class defines copy operations but no move operations. It therefore does not provide move efficiency.
- The class does not define a const overload for accessors/iterators, and `begin`/`end` do not support const objects.
- `insert` silently ignores invalid indices, whereas `operator[]` throws and `at` exits.
- This vector uses `new T[capacity]`, so its implementation requires default-constructible element types and assigns values into already-created array elements. It does not manage element lifetimes the way `std::vector` does.
- Exception safety is basic: for example, copy assignment deletes the old buffer before allocating the replacement. If allocation fails, the object may be left with a dangling pointer.
- Queue removal is linear, so the data structure is not suitable for workloads needing frequent high-volume front removals.
- `using namespace std` appears in a public header, which can pollute names in every file that includes it.
- There is no dedicated test suite or build configuration visible in the project directory; the sample `main` covers only the queue path.

## Compilation and run

From the repository root:

```sh
g++ -std=c++11 "C++ Project/OWN_STL/main.c++" -o own_stl
./own_stl
```

Expected output:

```text
Front: 10
Back : 30
Size : 3

After Pop
Front: 20
Back : 30
Size : 2
```

## Interview questions and answers

### 1. What is the main purpose of this project?

It practices implementing a generic dynamic array and using it as the storage layer for simplified stack and queue interfaces.

### 2. How does the vector grow?

It starts at capacity 2. When size equals capacity, `pushback` calls `reallocate` with twice the current capacity. The helper copies live values into a new array and releases the old allocation.

### 3. Why is append amortized O(1)?

Most appends write one element. Occasionally an append copies all existing elements during growth. Since capacity doubles, the total number of copied elements over many appends is bounded by a geometric series, giving constant amortized work per append.

### 4. How are the stack and queue different here?

Both append to the vector. The stack removes the last value with `popback`, giving LIFO order. The queue removes index zero with `erase(0)`, giving FIFO order but shifting the remaining values.

### 5. What happens when the sample inserts the third item?

The first two items fill capacity 2. The third append triggers reallocation to capacity 4, copies `10` and `20`, then stores `30` at index 2.

### 6. What does size represent, and how is it different from capacity?

Size counts logically stored elements. Capacity is the number of array slots allocated. In the sample after the third insertion, size is 3 and capacity is 4.

### 7. Why does the class need a destructor?

It owns memory allocated with `new[]`; its destructor uses `delete[]` to release that storage when the vector is destroyed.

### 8. Why implement a copy constructor and copy assignment operator?

A default shallow copy would copy only the pointer, causing two objects to own the same allocation and potentially double-delete it. The explicit operations allocate a new buffer and copy elements, creating independent storage.

### 9. What is the Rule of Three, and how does it apply?

A class that manages a resource and defines a destructor, copy constructor, or copy assignment operator generally needs all three. This class defines all three. In modern C++, the Rule of Five adds move constructor and move assignment, which this implementation lacks.

### 10. What is the complexity of `insert` and `erase`?

Both can be O(n) because they shift elements. Insertion at the end is cheaper in movement, though it may trigger a reallocation.

### 11. What does `begin` and `end` return?

They return raw pointers: `begin` points to the first slot, and `end` points one past the final live element. This matches the half-open range convention used by standard algorithms, though const support is absent.

### 12. How does bounds checking differ between `operator[]` and `at`?

In this code, both check indices, but `operator[]` throws `out_of_range`, while `at` prints a message and exits the entire process. This differs from the usual standard-library distinction and is inconsistent.

### 13. What happens if `front()` is called when the vector is empty?

There is no guard. It returns `arr[0]`, which is outside the logical range and must be treated as an invalid operation. Similar concerns apply to `back()` and `MyStack::top()`.

### 14. Does `MyQueue` provide constant-time removal?

No. `pop` calls `erase(0)`, whose loop shifts each later value left. Removal is O(n). A circular buffer or linked structure could avoid shifting.

### 15. What is the role of `reallocate`?

It creates a buffer of the requested capacity, copies `current_size` elements, releases the old array, then updates the pointer and capacity. It is private because it is an internal storage operation.

### 16. What is a key limitation of `new T[capacity]` for a generic container?

It constructs every slot and requires `T` to be default-constructible. A production vector-like container normally allocates raw storage and constructs only the elements in use.

### 17. Is the implementation exception-safe?

Not fully. If allocation or copying throws in `reallocate`, the object may not retain a safe, unchanged state. Copy assignment deletes the current buffer before allocating the replacement, so allocation failure can leave its pointer invalid. A temporary allocation and swap-based commit would improve this.

### 18. How would you improve the queue for frequent removals?

Use a circular buffer with head and tail indices, growing only when full, or use a linked queue. A circular buffer keeps normal push and pop operations O(1) amortized without shifting all values.

### 19. How would you test the vector beyond the sample?

Exercise empty, one-element, and multiple-element states; append across capacity boundaries; reserve and resize; insert/erase at beginning, middle, and end; invalid indices; copying and assignment; self-assignment; and nontrivial element types. Tests should also verify size, capacity, and element order after each step.

### 20. What does the current executable actually demonstrate?

Only queue behavior with integers: append, front/back access, size, and removal from the front. It does not demonstrate `MyStack`, most vector methods, error handling, or generic use with other types.

## Author

Dinesh
