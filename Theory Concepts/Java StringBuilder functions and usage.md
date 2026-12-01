Here is the updated, complete list of functions for `java.lang.StringBuilder` designed for Java 11 and above, incorporating the usage of `String.repeat()`.

### 1. Appending (Adding to the end)

* **`append(boolean b)`**
* **`append(char c)`**
* **`append(char[] str)`**
* **`append(char[] str, int offset, int len)`**
* **`append(double d)`**
* **`append(float f)`**
* **`append(int i)`**
* **`append(long l)`**
* **`append(Object obj)`**
* **`append(String str)`**
* **`append(StringBuffer sb)`**
* **`append(CharSequence s)`**
* **`appendCodePoint(int codePoint)`**

### 2. Inserting (Adding at a specific index)

* **`insert(int offset, boolean b)`**
* **`insert(int offset, char c)`**
* **`insert(int offset, char[] str)`**
* **`insert(int index, char[] str, int offset, int len)`**
* **`insert(int offset, double d)`**
* **`insert(int offset, float f)`**
* **`insert(int offset, int i)`**
* **`insert(int offset, long l)`**
* **`insert(int offset, Object obj)`**
* **`insert(int offset, String str)`**
* **`insert(int dstOffset, CharSequence s)`**
* **`insert(int dstOffset, CharSequence s, int start, int end)`**

### 3. Deleting and Replacing

* **`delete(int start, int end)`**: Removes characters from `start` up to `end-1`.
* **`deleteCharAt(int index)`**: Removes the char at the specified index.
* **`replace(int start, int end, String str)`**: Replaces substring with `str`.

### 4. Character Manipulation & Ordering

* **`setCharAt(int index, char ch)`**: Updates a character at a specific position.
* **`reverse()`**: Reverses the sequence of characters.

### 5. String Conversion and Capacity

* **`toString()`**: Converts the sequence to a `String`.
* **`substring(int start)`** / **`substring(int start, int end)`**: Returns a new `String` containing the specified substring.
* **`subSequence(int start, int end)`**: Returns a new character sequence.
* **`length()`**: Returns the number of characters currently in the builder.
* **`capacity()`**: Returns the total capacity currently allocated.
* **`ensureCapacity(int minimumCapacity)`**: Ensures capacity is at least equal to the specified minimum.
* **`trimToSize()`**: Attempts to reduce storage used by the character sequence.
* **`setLength(int newLength)`**: Sets the length of the character sequence.

### 6. Search

* **`indexOf(String str)`**: Returns index of first occurrence of the substring.
* **`indexOf(String str, int fromIndex)`**: Returns index of first occurrence after `fromIndex`.
* **`lastIndexOf(String str)`**: Returns index of last occurrence.
* **`lastIndexOf(String str, int fromIndex)`**: Returns index of last occurrence searching backward.

---

### Usage Example (Java 11+)

```java
StringBuilder sb = new StringBuilder();

// Using String.repeat() for efficient repetition
sb.append("=".repeat(5)); // "====="
sb.append(" Java ");
sb.append("11".repeat(2)); // "1111"

// Result: "===== Java 1111"
System.out.println(sb.toString());

```