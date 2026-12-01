# **Java OOP Revision: Access Modifiers & Static vs Non-Static**

## **1. Java access modifiers**

Access modifiers control **where a class, variable, constructor or method can be accessed from.**

| Modifier              | Same class | Same package | Different package (subclass) | Different package (non-subclass) |
| --------------------- | ---------- | ------------ | ---------------------------- | -------------------------------- |
| `private`             | Yes        | No           | No                           | No                               |
| Default (no modifier) | Yes        | Yes          | No\*                         | No                               |
| `protected`           | Yes        | Yes          | Yes\*                        | No                               |
| `public`              | Yes        | Yes          | Yes                          | Yes                              |

\* Protected access outside the package is available through inheritance, subject to Java's protected-access restrictions. Default members are not accessible outside their package, even through inheritance.

**Remember:**

- `private` → only within the enclosing top-level class.
- Default → package-level access.
- `protected` → package + subclasses outside the package.
- `public` → unrestricted by the member's access modifier, subject to enclosing type accessibility.

### **2. Nested classes and access modifiers**

Java supports nested classes inside other classes.

```
class Trie {
    private static class Node {
        public char ch;
        private boolean isEnd;
    }
}
```

There are two levels of access control:

| Level                         | What it controls                                               |
| ----------------------------- | -------------------------------------------------------------- |
| Outer class (`Node`)          | Who can access the nested class                                |
| Inner members (`ch`, `isEnd`) | Who can access its members, provided they can access the class |

Important concepts:

1. A private nested class cannot be accessed directly by unrelated external classes.
2. Its members do NOT automatically become private.
3. The enclosing class can access private members of its nested class.
4. A public member inside a private nested class is still inaccessible to external classes because they cannot access the nested class.

**Interview takeaway:** In a private nested class, declaring fields private is not strictly necessary for external encapsulation, but it is still good practice.

### **3. Static vs non-static**

This is an important distinction in Java.

| Concept                                 | Static                   | Non-static                    |
| --------------------------------------- | ------------------------ | ----------------------------- |
| Belongs to                              | Class                    | Object instance               |
| Requires object to access?              | No                       | Yes                           |
| Can access instance variables directly? | No                       | Yes                           |
| Can access static variables directly?   | Yes                      | Yes                           |
| Memory                                  | Class-level shared state | Each object has its own state |

Example:

```
class Employee {
    static String company = "ABC";
    String name;

    static void printCompany() {
        System.out.println(company);
        // System.out.println(name); // ERROR
    }

    void printName() {
        System.out.println(name);
        System.out.println(company);
    }
}
```

Why can't a static method access an instance variable?

Because a static method belongs to the class. There might be multiple instances, each having a different `name`. Java cannot know which instance's `name` you intend to access.

### **4. Static nested class vs non-static inner class**

This was the central concept in our Trie discussion.

**Static nested class**

```
class Trie {
    private static class Node {
        char ch;
    }
}
```

- Does not hold an implicit reference to the enclosing Trie instance.
- Cannot directly access instance members of Trie.
- Can access static members of Trie.
- Can be instantiated without a Trie object (if its access permits).

**Non-static inner class**

```
class Trie {
    private class Node {
        char ch;
    }
}
```

- Holds an implicit reference to the enclosing Trie instance.
- Can directly access instance members of Trie.
- Requires an enclosing Trie instance to instantiate.
- Can access both static and instance members of Trie.

**When should you use which?**

| Situation                                                   | Preferred  |
| ----------------------------------------------------------- | ---------- |
| Nested class doesn't need outer instance state              | Static     |
| Nested class needs outer instance state                     | Non-static |
| Independent data structure node (Trie, Tree, LinkedList)    | Static     |
| Inner object logically belongs to a specific outer instance | Non-static |

Remember: `static` on a nested class does NOT mean its objects or fields are shared.

### **5. Static vs non-static variables inside a nested class**

This is another distinction worth remembering.

```
private static class Node {
    char ch;
    boolean isEnd;
    static int count;
}
```

| Variable | Meaning                                |
| -------- | -------------------------------------- |
| `ch`     | Each Node has its own character        |
| `isEnd`  | Each Node has its own word-ending flag |
| `count`  | Shared across all Node instances       |

For a Trie, `ch`, `map`, and `isEnd` should be instance variables because every node has independent state.

### **6. Constructor access modifiers**

Constructors follow the same access-control principles as other members.

| Modifier    | Who can instantiate?                                                                  |
| ----------- | ------------------------------------------------------------------------------------- |
| `private`   | Only code with access within the enclosing class (including enclosing/nested classes) |
| Default     | Same package                                                                          |
| `protected` | Same package and eligible subclasses                                                  |
| `public`    | Anywhere the class is accessible                                                      |

Example:

```
class Trie {
    private static class Node {
        private Node(char ch) {
            // ...
        }
    }

    public Trie() {
        Node root = new Node('\0'); // VALID
    }
}
```

The outer class can invoke the private constructor of its nested class.

### **7. Other commonly tested concepts**

| Concept           | What to remember                                        |
| ----------------- | ------------------------------------------------------- |
| Static methods    | Cannot use `this` or `super`                            |
| Static methods    | Cannot directly access instance variables/methods       |
| Instance methods  | Can access both static and instance members             |
| Static blocks     | Execute when the class is initialized                   |
| Final variable    | Can be assigned only once                               |
| Final method      | Cannot be overridden                                    |
| Final class       | Cannot be extended                                      |
| Private methods   | Cannot be overridden (they are not inherited)           |
| Static methods    | Can be hidden, not overridden                           |
| Abstract methods  | Cannot be static, private or final                      |
| Top-level classes | Can be public or package-private, not private/protected |
| Nested classes    | Can use all four access modifiers                       |

## **8. Your Trie: Putting everything together**

This is how I'd write your implementation in an interview:

```
class Trie {

    private static class Node {
        private HashMap<Character, Node> map;
        private boolean isEnd;

        private Node() {
            map = new HashMap<>();
        }
    }

    private Node root;

    public Trie() {
        root = new Node();
    }

    public void insert(String word) {
        Node temp = root;

        for (char ch : word.toCharArray()) {
            if (!temp.map.containsKey(ch)) {
                temp.map.put(ch, new Node());
            }

            temp = temp.map.get(ch);
        }

        temp.isEnd = true;
    }

    public boolean search(String word) {
        Node temp = root;

        for (char ch : word.toCharArray()) {
            if (!temp.map.containsKey(ch)) {
                return false;
            }

            temp = temp.map.get(ch);
        }

        return temp.isEnd;
    }
}
```

Notice the design decisions:

| Component        | Modifier         | Reason                                     |
| ---------------- | ---------------- | ------------------------------------------ |
| `Node`           | `private static` | Internal class; doesn't need Trie instance |
| `map`            | `private`        | Internal node state                        |
| `isEnd`          | `private`        | Internal node state                        |
| Node constructor | `private`        | Only Trie needs to create nodes            |
| `root`           | `private`        | Hide internal structure                    |
| `insert()`       | `public`         | Exposed API                                |
| `search()`       | `public`         | Exposed API                                |

