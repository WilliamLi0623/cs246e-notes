[Linear Collections and Memory Management <<](./problem_4.md) | [**Home**](../README.md) | [>> The Copier is broken!](./problem_6.md)

# Problem 5: You're Doing It Wrong!

## **2025-09-10**

- **Problems**
  - What if we forget to call `make_vector`? (uninitialized object)
  - What if we forget to call `dispose`? (memory leak)
- How can we make this more robust (easier to do correctly and harder to make it incorrect)?

### **Introduction to Classes**

First concept in OOP - functions inside structs

```C++
struct Student {
    int assns, mt, final;

    float grade() {
        return assns * 0.4 + mt * 0.2 + final * 0.4;
    }
};
```

- Structures that can contain functions - called **classes**
- Functions inside of structs - called **methods**
- Instances of a class - called **objects**

```C++
Student s {60, 70, 80};
cout << s.grade();
```

`s` is an object, `.grade()` is a method.

What do `assns`, `mt`, `final`, mean within `grade() {...}`?

- Fields of the _current_ object, the receiver of the method call (ie. `s`)

Formally, methods differ from functions in that methods take an implicit parameter called `this`, that is a pointer to the receiver object.

- `s.grade()` gets `this == &s`

Could have written (equivalent):

```C++
struct Student {
    // ...
    float grade() {
        return this->assns * 0.4 + this->mt * 0.2 + this->final * 0.4;
    }
};
```

or

```C++
Student::float grade() {
    return this->assns * 0.4 + this->mt * 0.2 + this->final * 0.4;
}
```

### **Initializing objects**

```C
Student s {60, 70, 80};
```

- C style struct initialization
- Field by field
- OK, but limited

Better initialization method: a constructor.

```C++
struct Student {
    int assns, mt, final;
    Student(int assns, int mt, int final) {
        this->assns = assns;
        this->mt = mt;
        this->final = final;
    }
};

// Now we can call
Student s {70, 80, 90};
// Now calls the constructor with args 70, 80, 90
```

**Note:** Once the constructor is defined, the C style field-by-field initialization is no longer available

## **2025-09-11**

**Equiv:**

```C++
Student s = Student{70, 80, 90};
```

Unified initialization using braces:

```C++
int x {5}; // this is possible and is similar to int x = 5;
```

**Heap:**

```C++
Student *p = new Student{70, 80, 90};
delete p;
```

**Advantages of constructors:**

- Default parameters
- Overloading, as long as signatures are different.
- Sanity checks, making sure the initialization makes sense and if they don't, try to correct them somehow.

Ex.

```C++
struct Student {
    Student(int assns = 0, int mt = 0, int final = 0) {
        this->assns = assns;
        ...
    }
};

Student laura {70};  // 70, 0 , 0
Student newKid; // 0, 0, 0
```

**Note:** Every class comes with a **default constructor** (constructor that takes no arguments).

- The default constructor will try to initialize any fields that are objects by calling their own constructor.

Ex.

```C++
Node n;  // Default constructor, Node has an int and a pointer in which both are not objects, so default constructor does nothing in this case.
```

This goes away if you write any constructor.

Ex.

```C++
struct Node {
    int data;
    Node* next;

    Node (int data, Node* next = nullptr) {
        this->data = data;
        this->next = next;
    }
};

Node n {3};  // GOOD
Node n;  // BAD - no default constructor, won't compile
```

The constructor now can accept either 1 or 2 arguments, but not 0 because it's not the default.

The first two are equivalent:

```C++
Node n{};
Node n;
Node n(); // but watch out for this, this is prototype for function
```

### **Object creation protocol**

When an object is created, there are 4 steps:

1. Space is allocated, we need space to hold it.
2. (later)
3. Fields are constructed in declaration order (field constructors are called for fields that are objects)
4. Constructor body runs

Field initialization should happen in step 3, but constructor body happens in step 4

Consequence: object fields are initialized twice (step 4 is considered assignment step):

```C++
struct Student {
    int assns, mt, final;
    std::string name; //string is an object

    Student (std::string name, int assns, int mt, int final) {
        this->name = name;  // etc...
    }
};

Student mike {"Mike", 90, 70, 60};
// name default-initialized in step 3 ("")
// then reassigned in step 4 ("Mike")
```

**To fix:** the Member Initialization List (MIL)

```C++
struct Student {
    Student (string name, int assns, int mt, int final):
        name{name}, assns{assns}, mt{mt}, final{final}  // Step 3
    {  // Step 4

    }
}
```

where the inside is the params, and the outside is the class fields.

Changing the order in the MIL will not change the order in which the fields are initialized, they will be in declaration order.

MIL _must_ be used for fields that are

- Constants
- References
- Objects

In general, it should be used as much as possible.

Careful: single argument constructors

```C++
struct Node {
    Node(int data, Node* next = nullptr): data{data}, next{next} {}
}
```

- Single argument constructors create implicit conversions

```C++
Node n {4};     // OK
Node n = 4;     // OK - implicity converted from int to Node

void f(Node n);
f(4); // Will compile - maybe trouble
```

However you can add an `explicit` keyword to disable the implicit conversion

```C++
explicit struct Node {
    Node(int data, Node* next = nullptr): ... {}
}

Node n {4};  // OK
Node n = 4;  // BAD, won't compile

f(4) // BAD, won't compile
f(Node {4}) // OK
```

### **Object Destructor**

A method called the **destructor** (dtor) runs automatically

- Built-in dtor: calls dtor on all fields that are objects
- Object destruction protocol:
  1. Dtor body runs
  2. Fields destructed (dtors called on fields that are objs) in reverse declaration order
  3. (Later)
  4. Space deallocated

```C++
struct Node {
    int data;
    Node* next;
};
```

In this case the built-in destructor does nothing because neither field is an object

If we have:

```C++
Node* n = new Node {3, new Node {4, new Node {5, nullptr}}}
delete n;  // only deletes the first node (memory leak!)
```

We can fix this by writing our own destructor:

```C++
struct Node {
    ...

    ~Node() {
        delete next;
    }
};

delete n;  // Now frees the whole list
```

- This is recursion, it does consume stack space, base case is when `next = nullptr`, in which `delete nullptr` is safe.
- If you run out of stack space, you are probably using wrong data structure.
- We can avoid this with encapsulation.

Also:

```C++
{
    Node n {1, new Node {2, new Node {3, nullptr}}};
}  // Scope of n ends; whole list is freed
```

Objects:

- Proper constructions and destructions of objects
- A constructor always runs when they are created
- A destructor always runs when they are destroyed

Back to the vector example-turn into a class
#### vector.cc

```C++
export module vector

namespace CS246E {
    export struct vector {
        size_t size, cap;
        int *theVector;

        vector();
        size_t size();
        int &itemAt(size_t i);
        void push_back();
        void pop_back();
        ~vector();
    };
}
```

#### vector-impl.cc

```C++
module vector

void increaseCap(CS246E::vector &v) {
    ...
}

CS246E::vector::vector(): 
    size{0}, cap{1}, theVector{new int[1]} {
}

size_t CS246E::vector::size() {
    return n;
}

// Etc.

CS246E::vector::~vector() {
    delete[] theVector;
}
```

#### main.cc

```C++
import vector;
using CS246E::vector;
int main() {
    vector v;   // Constructor is already called - no make_vector
    v.push_back(1);
    v.push_back(10);
    v.push_back(100);
    v.itemAt(0) = 2;
}   // No dispose - destructor cleans v up
```

---
[Linear Collections and Memory Management <<](./problem_4.md) | [**Home**](../README.md) | [>> The Copier is broken!](./problem_6.md)
