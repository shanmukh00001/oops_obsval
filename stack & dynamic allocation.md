**Objects are not necessarily stored on the stack.** It depends on how you create them. Also, a copy constructor works whether an object is created on the stack or dynamically on the heap.

# 1. Stack allocation vs. dynamic allocation

Consider your `Student` class:

```
class Student {
public:
    int id;
    int age;
    string name;
    int nos;

    Student(int id, int age, string name, int nos) {
        this->id = id;
        this->age = age;
        this->name = name;
        this->nos = nos;
    }
};
```

There are two common ways to create a `Student` object.

## A. Creating an object normally (automatic storage)

```
int main() {
    Student A(1, 15, "Rahul", 6);

    return 0;
}
```

Conceptually, the object is stored in automatic storage, which is typically implemented using the stack.

```
                 STACK
          ┌──────────────────┐
          │ Student A        │
          │                  │
          │ id   = 1         │
          │ age  = 15        │
          │ name = "Rahul"   │
          │ nos  = 6         │
          └──────────────────┘
```

When execution leaves the scope containing `A`, its lifetime ends automatically.

For example:

```
void fun() {
    Student A(1, 15, "Rahul", 6);
} // A is destroyed here
```

You don't need to manually destroy `A`.

**Important:** The C++ language specifies storage duration and object lifetime, not that every automatic object must physically live on a hardware stack. The stack is the usual implementation.

---

## B. Creating an object dynamically using `new`

Now consider:

```
int main() {
    Student* ptr = new Student(1, 15, "Rahul", 6);

    delete ptr;

    return 0;
}
```

Here, `new` dynamically creates a `Student` object.

Conceptually:

```
             STACK                         HEAP
       ┌────────────────┐          ┌──────────────────┐
       │ ptr            │          │ Student object   │
       │                │          │                  │
       │ stores address ├─────────►│ id   = 1         │
       │ of the object  │          │ age  = 15        │
       └────────────────┘          │ name = "Rahul"   │
                                   │ nos  = 6         │
                                   └──────────────────┘
```

Let's understand the statement:

```
Student* ptr = new Student(1, 15, "Rahul", 6);
```

It does two things:

1. `new Student(...)` creates a `Student` object with dynamic storage duration and invokes its parameterized constructor.
2. `ptr` stores the address of that object.

Notice the difference:

- `ptr` is a pointer variable.
- The actual `Student` object is dynamically allocated.

The pointer variable itself is local to `main()` and typically lives on the stack. The dynamically allocated object lives in the free store, commonly called the heap.

### Accessing the object

With a normal object:

```
A.age = 20;
cout << A.age;
```

With a pointer:

```
ptr->age = 20;
cout << ptr->age;
```

The arrow operator `->` accesses a member through a pointer.

This:

```
ptr->age
```

is equivalent to:

```
(*ptr).age
```

The `*` dereferences the pointer to access the object it points to.

### What does `delete ptr` do?

```
delete ptr;
```

This destroys the dynamically allocated object and releases its storage.

Afterward, `ptr` still contains the old address, but that address is no longer valid for accessing the destroyed object. Such a pointer is called a **dangling pointer**.

A common defensive practice is:

```
delete ptr;
ptr = nullptr;
```

However, in modern C++, smart pointers usually make manual memory management unnecessary.

---

# 2. Now let's connect this to the copy constructor

Recall your copy constructor:

```
Student(const Student& other) {
    this->id = other.id;
    this->age = other.age;
    this->name = other.name;
    this->nos = other.nos;
}
```

It creates a new object using an existing object.

## Case 1: Copying a stack object

```
Student A(1, 15, "Rahul", 6);

Student B(A);
```

The copy constructor runs to initialize `B`.

Conceptually:

```
STACK
┌──────────────────┐
│ Student A        │
│ id = 1           │
│ age = 15         │
│ name = Rahul     │
│ nos = 6          │
├──────────────────┤
│ Student B        │
│ id = 1           │
│ age = 15         │
│ name = Rahul     │
│ nos = 6          │
└──────────────────┘
```

These are two independent objects.

Now execute:

```
B.age = 20;
```

The result is:

```
A.age = 15
B.age = 20
```

Changing `B` does not change `A`.

Why? Because the copy constructor copied the members into a new object.

## Case 2: Copying a dynamically allocated object

You can also create a copy of a dynamically allocated object:

```
Student* ptr1 = new Student(1, 15, "Rahul", 6);

Student B(*ptr1);

delete ptr1;
```

Let's examine this carefully.

### Step 1

```
Student* ptr1 = new Student(1, 15, "Rahul", 6);
```

This creates a dynamic `Student` object.

### Step 2

```
Student B(*ptr1);
```

Here, `*ptr1` accesses the actual `Student` object, not the pointer itself.

The copy constructor receives a reference to that object and initializes `B` from its members.

The result is:

```
STACK                              HEAP
┌────────────────────┐             ┌──────────────────┐
│ ptr1               │────────────►│ Original Student │
│                    │             │ id = 1           │
├────────────────────┤             │ age = 15         │
│ Student B          │             │ name = Rahul     │
│ id = 1             │             │ nos = 6           │
│ age = 15           │             └──────────────────┘
│ name = Rahul       │
│ nos = 6            │
└────────────────────┘
```

### Step 3

```
delete ptr1;
```

The dynamically allocated object is destroyed.

But `B` remains alive because it is a separate object.

This demonstrates an important principle:

**Copying an object does not copy its storage location. It initializes a new object using the source object's state.**

---

# 3. What if a class itself contains dynamically allocated memory?

This is where copy constructors become particularly important.

Consider a class that owns a dynamically allocated integer:

```
class Student {
public:
    int* marks;

    Student(int value) {
        marks = new int(value);
    }

    ~Student() {
        delete marks;
    }
};
```

Create an object:

```
Student A(90);
```

The memory layout is conceptually:

```
STACK                         HEAP
┌────────────────┐           ┌──────────┐
│ Student A      │           │   90     │
│ marks ─────────┼──────────►│  int     │
└────────────────┘           └──────────┘
```

The `Student` object contains a pointer, and that pointer refers to a dynamically allocated integer.

Now suppose you write:

```
Student B(A);
```

If the compiler-generated copy constructor is used, it copies the pointer value.

It does **not** allocate a new integer or copy the integer's contents into a new allocation.

Conceptually:

```
       Student A                       Student B
      ┌────────────┐                  ┌────────────┐
      │ marks ─────┼──────┐           │ marks ─────┼─────┐
      └────────────┘      │           └────────────┘     │
                          ▼                              │
                       ┌──────┐◄─────────────────────────┘
                       │  90  │
                       └──────┘
```

Both objects now point to the same integer.

This is called a **shallow copy**.

### Why is this dangerous?

When the objects are destroyed, both destructors attempt to execute:

```
delete marks;
```

The first destructor releases the integer's memory. The second then attempts to release the same memory again.

This is a **double-delete bug**, which causes undefined behavior.

So, when a class manually owns dynamically allocated memory, you must consider how copying should work.

---

# 4. Deep copy: The solution

A **deep copy** creates a separate allocation and copies the value into it.

Here is a corrected version:

```
#include <iostream>
using namespace std;

class Student {
public:
    int* marks;

    Student(int value) {
        marks = new int(value);
    }

    // Deep-copy constructor
    Student(const Student& other) {
        marks = new int(*other.marks);
    }

    ~Student() {
        delete marks;
    }
};

int main() {
    Student A(90);
    Student B(A);

    *B.marks = 50;

    cout << *A.marks << endl;  // 90
    cout << *B.marks << endl;  // 50

    return 0;
}
```

### How does the copy constructor work?

```
Student(const Student& other) {
    marks = new int(*other.marks);
}
```

Break it down:

- `other.marks` accesses the pointer in the original object.
- `*other.marks` retrieves the integer value stored there.
- `new int(*other.marks)` allocates a new integer and initializes it with that value.
- `marks` in the new object points to the new allocation.

The result:

```
Student A                     Student B
┌────────────┐                ┌────────────┐
│ marks ─────┼──► [90]        │ marks ─────┼──► [90]
└────────────┘                └────────────┘
                    Separate allocations
```

Changing `B`'s integer to `50` does not affect `A`.

**Important C++ rule:** If a class owns a resource and defines a custom destructor or copy behavior, you must consider the _Rule of Three_ (destructor, copy constructor, copy-assignment operator). Modern C++ often avoids these problems by using `std::vector`, `std::string`, and smart pointers rather than manually managing raw memory.

---

# 5. Modern C++: Prefer smart pointers when appropriate

Instead of manually writing `new` and `delete`, C++ provides smart pointers.

For example:

```
#include <iostream>
#include <memory>
using namespace std;

int main() {
    auto ptr = make_unique<int>(90);

    cout << *ptr << endl;

    return 0;
}
```

`make_unique<int>(90)` dynamically allocates an integer and returns a `unique_ptr` that owns it.

When `ptr` goes out of scope, the memory is automatically released.

One important distinction: a `unique_ptr` cannot be copied, because it represents exclusive ownership. If you need independent copies, you can explicitly copy the underlying value or implement an appropriate deep-copy operation.

---

## Summary

|Concept|Meaning|
|---|---|
|Automatic object|Its lifetime is managed automatically, usually using stack storage|
|Dynamic allocation|An object is created with `new` and generally requires `delete` if using raw pointers|
|Pointer|Stores an address|
|Copy constructor|Initializes a new object from an existing object|
|Shallow copy|Copies pointer values, potentially sharing the same allocation|
|Deep copy|Creates independent allocations and copies their contents|
|`delete`|Destroys a dynamically allocated object and releases its storage|
|Smart pointer|Manages dynamically allocated resources automatically|
[[Encapsulation]]