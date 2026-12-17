[Linear Collections and Modularity <<](./problem_3.md) | [**Home**](../README.md) | [>> You're Doing It Wrong!](./problem_5.md)

# Problem 4: Linear Collections and Memory Management

## **2025-09-09**

**Readings:** 7.7.1, 14, 16.2

**Arrays**
`int a[10];`

- On the stack, fixed size

```
┏━━━━━━━━━━━━━┓
┣━━━━━━━━━━━━━┫
┣━━━━━━━━━━━━━┫
┣━━━━━━━━━━━━━┫
┣━━━━━━━━━━━━━┫
┣━━━━━━━━━━━━━┫
┗━━━━━━━━━━━━━┛
---------------
```

On the heap:

- `int *p = new int[10];`

````
┏━━━━━━━━━━━━━┓
┣━━━━━━━━━━━━━┫<┅┅┅┅┅┅┅┅┅┅┅┅┓
┣━━━━━━━━━━━━━┫             ┇
┣━━━━━━━━━━━━━┫             ┇
┣━━━━━━━━━━━━━┫             ┇
┣━━━━━━━━━━━━━┫             ┇
┗━━━━━━━━━━━━━┛ // stack    ┇
```                         ┇
┏━━━━━━━━━━━━━┓ // heap     ┇
┣━━━━━━━━━━━━━┫             ┇
┣━━━━━━━━━━━━━┫             ┇
┗━━━━━━━━━━━━━┛ p ┅┅┅┅┅┅┅┅┅┅┛
---------------
````

---

- To delete: `delete[] p;`
- Use `new` with `delete`, and `new [...]` with `delete[]`
- Mismatching these is undefined behaviour

**Why do we have a separate form of delete?**

> Philosophy in C++: If you are not gonna use it, you shouldn't have to pay for it.

- If you have an array of items, and u need to deallocate that array, you need to know how many items there were / how big the memory we need to get rid of. Therefore, when you declare that array, you need to store how much memory you used.
- But in special case of allocating 1 object, not an array, then why should I pay for that extra cost of saying "hey this is an object of size 1". So instead, C++ said "I know how big one object is" and so the compiler has the option if you are allocating one object, to not store that extra size information becuase its known. Therefore, the ordinary delete would not looking for sizes because it knows it was deleting one thing. Hence, having a separate form of delete for single object allows for potential optimization where you don't have to worry about checking sizes.

**Problem:** What if our array isn't big enough (when deleting)?

Note: no `realloc` for `new`/`delete`

Use abstraction to solve the problem

- Another philosophy here is, C++ is hard, and we are going to do all the hard work so that our users (in this case, not the application users but rather the developer that uses our code) have a pleasant time coding in C++.

#### vector.cc

```C++
export module vector;

namespace CS246E {
    export struct vector {
        int *theVector;
        size_t size, cap;
    };

    export vector make_vector();
    export size_t size(const vector &);
    export int &itemAt(const vector &v, size_t i);
    export void push_back(vector &v, int x);
    export void pop_back(vector&v);
    export void dispose(vector &v);
}
```

#### vector-impl.cc

```C++
module vector;
void increaseCap(CS246E::vector &v) {
    if(v.size==v.cap) {
        int *newVec = new int[2*v.cap];
        for (size_t i = 0; i < v.cap; ++i)
            newVec[i] = v.theVector[i];
        delete [] v.theVector;
        v.theVector = newVec;
        v.cap*=2;
    }
}
namespace CS246E {
    vector make_vector() {
        vector v {new int [1], 0, 1};
        return v;
    }
    size_t size(const vector &v) {
        return v.size;
    }
    int &itemAt(const vector &v, size_t i) {
        return v.theVector[i];
    }
    void push_back(vector &v,int n) {
        increaseCap(v);
        v.theVector[v.size++] = n;
    }
    void pop_back(vector &v) {
        if(v.size > 0)
            --v.size;
    }
    void dispose(vector &v) {
        delete [] v.theVector;
    }
}
```

#### main.cc

```C++
import vector;
using CS246E::vector;  // only allows you to use vector without CS246E::

int main() {
    vector v = CS246E::make_vector();
    push_back(v, 1);
    push_back(v, 10);
    push_back(v, 100);  // Can add as many items as we want without worrying about allocation
    itemAt(v, 0) = 2;
    dispose(v);
}
```

## **2025-09-10**

**Question:** Why don't we have to say `CS246E::push_back`, `CS246E::itemAt`, `CS246E::dispose?`

**Answer:** Argument-Dependent Lookup (ADL) - aka Koenig lookup

- If the type of a function f's argument belongs to a `namespace n`, then C++ will search the `namespace n`, as well as the current scope, for a function matching f.

This is the reason why we can say

```C++
std::cout << x
// rather than
std::operator<< (std::cout, x)
```

---
[Linear Collections and Modularity <<](./problem_3.md) | [**Home**](../README.md) | [>> You're Doing It Wrong!](./problem_5.md)
