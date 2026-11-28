#include <iostream>
#include <string>
using namespace std;

class Student {
public:
    // Attributes
    int id;
    int age;
    string name;
    int nos;

    // Constructor
    Student() {
        cout << "Student Default constructor called" << endl;
    }

    // Methods
    void study() {
        cout << this->name << " Studying" << endl;
    }

    void sleep() {
        cout << this->name << " Sleeping" << endl;
    }

    void bunk() {
        cout << this->name << " Bunking" << endl;
    }

    // Destructor
    ~Student() {
        cout << "Student destructor called" << endl;
    }
};

int main() {
    Student s1;

    s1.id = 101;
    s1.age = 20;
    s1.name = "Rahul";
    s1.nos = 5;

    s1.study();
    s1.sleep();
    s1.bunk();

    return 0;
}




------------will this not works if id dint use the this key word?------------

Good question! **It depends on whether the constructor parameter and the class attribute have the same name.**

Let's understand both cases.

## 1. When you use this->

Consider this constructor:

```
class Student {
public:
    int id;

    Student(int id) {
        this->id = id;
    }
};
```

When you create an object:

```
Student A(10);
```

The assignment is:

```
this->id = id;
```

- this->id refers to the object's attribute.
- id refers to the constructor parameter.

Therefore, the object's attribute becomes 10.

## 2. What happens if you remove this->?

Suppose you write:

```
class Student {
public:
    int id;

    Student(int id) {
        id = id;
    }
};
```

And create an object:

```
Student A(10);
```

**Will A.id become 10? No!**

Here's why.

Inside the constructor, the parameter id has the same name as the class attribute id.

In this situation, the parameter **shadows** the class attribute. That means the name id refers to the parameter, not the attribute.

Consequently:

```
id = id;
```

is equivalent to:

```
// Assign the parameter to itself
parameter_id = parameter_id;
```

The object's attribute remains uninitialized.

For example:

```
Student A(10);
cout << A.id;
```

Reading the uninitialized A.id results in **undefined behavior**.

---

## 3. What if the parameter has a different name?

In that case, you don't need this->.

```
class Student {
public:
    int id;

    Student(int studentId) {
        id = studentId;
    }
};
```

Now:

- id refers to the class attribute because no local variable or parameter named id shadows it.
- studentId refers to the constructor parameter.

So this works correctly:

```
Student A(10);
cout << A.id;  // Output: 10
```

## 4. Best practice: Use a member initializer list

C++ provides an even better way to initialize attributes:

```
class Student {
public:
    int id;

    Student(int id) : id(id) {}
};
```

Here, the two occurrences of id have different meanings:

```
Student(int id) : id(id) {}
                 // ↑  ↑
                 // |  Parameter
                 // Member being initialized
```

The name before the parentheses identifies the class member; the name inside refers to the constructor parameter.

This initializes the member directly.

### Remember these three cases

|Code|Works correctly?|Reason|
|---|---|---|
|this->id = id;|Yes|Explicitly distinguishes the member from the parameter|
|id = id;|No|The parameter shadows the member|
|id = studentId;|Yes|The parameter has a different name|
|Student(int id) : id(id) {}|Yes|Uses a member initializer list|

### Quick understanding check

Suppose you write:

```
class Student {
public:
    int age;

    Student(int x) {
        age = x;
    }
};
```



there will be types of creating the constuctors and allocation of memory and [[stack & dynamic allocation]]


