Here are the common functions for `java.util.ArrayDeque`, categorized by their behavior.

### 1. Insertion (Adding Elements)

* **`addFirst(e)`**: Inserts at the front. Throws exception if full (though `ArrayDeque` rarely fills up due to resizing).
* **`addLast(e)`** / **`add(e)`**: Inserts at the end.
* **`offerFirst(e)`**: Inserts at the front. Returns `false` if it cannot add.
* **`offerLast(e)`** / **`offer(e)`**: Inserts at the end. Returns `false` if it cannot add.
* **`push(e)`**: Same as `addFirst`. Used for **Stack** behavior.

### 2. Removal (Removing Elements)

* **`removeFirst()`**: Removes and returns the first element. Throws `NoSuchElementException` if empty.
* **`removeLast()`**: Removes and returns the last element. Throws `NoSuchElementException` if empty.
* **`pollFirst()`**: Removes and returns the first element. Returns `null` if empty.
* **`pollLast()`**: Removes and returns the last element. Returns `null` if empty.
* **`pop()`**: Same as `removeFirst`. Used for **Stack** behavior. Throws exception if empty.
* **`remove(Object o)`**: Removes the first occurrence of the specified element.

### 3. Examination (Looking at Elements)

* **`getFirst()`**: Returns the first element without removing it. Throws `NoSuchElementException` if empty.
* **`getLast()`**: Returns the last element without removing it. Throws `NoSuchElementException` if empty.
* **`peekFirst()`** / **`peek()`**: Returns the first element. Returns `null` if empty.
* **`peekLast()`**: Returns the last element. Returns `null` if empty.

### 4. Basic Operations

* **`size()`**: Returns the number of elements.
* **`isEmpty()`**: Returns `true` if empty.
* **`clear()`**: Removes all elements.
* **`contains(Object o)`**: Returns `true` if the element is present.

### Usage Example

```java
Deque<Integer> deque = new ArrayDeque<>();

// Queue behavior
deque.offerLast(10); // [10]
deque.offerLast(20); // [10, 20]
deque.pollFirst();   // returns 10, deque is [20]

// Stack behavior
deque.push(30);      // [30, 20]
deque.pop();         // returns 30, deque is [20]

```