[Do You Expect Me to be Able to Do Something Like That? <<](./problem_30.md) | [**Home**](../README.md) | [>> Move / Forward Implementation](./problem_32.md)

# Problem 31: I Want an Even Faster Vector
## **2025-11-19**

In the good old days of C, you could copy an array (even an array of structs!) very quickly by calling a function `memcpy` (similar to `strcpy`, but for arbitrary memory, not just characters).

`memcpy` was probably written in assembly, and was as fast as the machine could possibly be.

Now in C++, copies invoke copy constructors, which are costly function calls.

Can we go back to these simpler times?

In C++, a type is considered **POD (plain old data)** if it:
- Has a trivial default constructor (equiv. to `= default`).
- Is trivially copyable.
  - Big 5 all have default implementations.
- Is standard layout.
    - No virtual methods or bases.
    - All members have the same visibility.
    - No reference members.
    - No fields in both class & subclass, or in more than one base class.

For POD types, semantics is compatible with C, and `memcpy` is safe to use.

How can we use it? - Only safe to use if `T` is a POD type

## **2025-11-20**

_One option:_

```C++
template<typename T> class vector {
private:
    size_t n, cap;
    T *theVector;
public:
    // ...
    vector(const vector &other): 
        theVector{static_cast<T*>(operator new (other.n * sizeof(T)))}, n{other.n}, cap{other.cap} {
        // value is true if T is pod, false otherwise
        if (std::is_pod_v<T>) {
            memcpy(theVector, other.theVector, n * sizeof(T));
        } else {
            // as before
        }
    }
}
```

Works... But condition is evaluated at run-time, but the result is known at compile-time (compiler may or may not optimize)

_Second option (at compile-time, outdated):_
- Make two versions of the constructor, both templates, have exactly one of them be valid based on `std::is_pod_v<T>`. Then SFINAE will pick up the valid one.

```C++
template<typename T> class vector {
// ...
public:
    template<typename X = T>
    vector(enable_if<std::is_pod_v<X>, const T&>::type other): 
        theVector{static_cast<T*>(operator new (other.n * sizeof(T)))}, n{other.n}, cap{other.cap} {
            memcpy(theVector, other.theVector, n * sizeof(T));
        }

    template<typename X = T>
    vector(enable_if<!std::is_pod_v<X>, const T&>::type other):
        theVector{static_cast<T*>(operator new (other.n * sizeof(T)))}, n{other.n}, cap{other.cap} {
            // original implementation
        }
}
```

How does it work?

```C++
template<bool b, typename T> struct enable_if;
template<typename T> struct enable_if<true, T> {
    using type = T;
};
```

_Third option (concepts):_

```C++
template <typename T> class vector {
    // ...
public:
    template<typename X = T> requires std::is_pod_v<X>
    vector(const T &other): 
        theVector{static_cast<T*>(operator new (other.n * sizeof(T)))}, n{other.n}, cap{other.cap} {
            memcpy(theVector, other.theVector, n * sizeof(T));
        }

    template<typename X = T> requires !std::is_pod_v<X>
    vector(const T &other):
        theVector{static_cast<T*>(operator new (other.n * sizeof(T)))}, n{other.n}, cap{other.cap} {
            // original implementation
        }
};
```

So this compiles, but it crashes. Why? If you put debugging print statements, in these copy constructors, they don't print.
- We're getting the provided copy constructor => shallow copies.
- These templates are not enough to suppress the generation of the provided copy constructor. - And a non-templated match is always preferred over a templated match.

What can we do about this? Could try:

```C++
vector (const vector &) = delete;
```

Not allowed, can't disable the copy constructor and still write one.

Solution that actually works: **overloading**

```C++
template<typename T> class vector {
    // ...
    // A dummy structure just give me a type so I can overload on.
    struct dummy{};
public:
    vector(const vector &other): vector{other, dummy{}} {}

    template<typename X = T> requires is_pod_v<X>
    vector(const vector &other, dummy) { ... }

    template<typename X = T> requires !is_pod_v<X>
    vector(const vector &other, dummy) { ... }
};
```

_Forth option (constexpr if):_
If you just want to use a compile-time value to choose between implementations, there is an easier way.

```C++
template <typename T> class vector {
    // ...
    struct dummy{};
public:
    vector (const vector &other): theVector{static_cast<T*>(operator new (other.n * sizeof(T)))}, n{other.n}, cap{other.cap} {
        if constexpr (std::is_pod_v<T>) {
            memcpy(theVector, other.theVector, n * sizeof(T));
        } else {
            // original implementation
        }
    }
};
```

For constexpr if:
- Condition must be a compile-time value.
- Non-matching branch is **discarded**.

---
[Do You Expect Me to be Able to Do Something Like That? <<](./problem_30.md) | [**Home**](../README.md) | [>> Move / Forward Implementation](./problem_32.md)
