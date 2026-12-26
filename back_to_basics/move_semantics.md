# Move semantics

Source: [Move Semantics in C++ - The Cherno](https://www.youtube.com/watch?v=ehMg6zvXuMY)

Move semantics: transfer resources from one object to another instead of copying them.

Useful when the source is a temporary, or when the source will not be needed again.

## Example

Basic `Entity` class: it stores a `String` member, `m_Name`, and can print it.

```cpp
class Entity {
    String m_Name;
public:
    void PrintName();
};
```

A temporary `String` is passed to `Entity`:

```cpp
Entity entity(String("Cherno"));
entity.PrintName();
```

Question: does `m_Name` copy the temporary's character buffer, or take it over?

## Step 1: `String` owns a heap buffer

```cpp
class String {
public:
    String(const char* string) {
        std::cout << "Created!\n";
        m_Size = std::strlen(string);
        m_Data = new char[m_Size];
        std::memcpy(m_Data, string, m_Size);
    }

    ~String() {
        std::cout << "Destroyed!\n";
        delete[] m_Data;
    }

    void Print() const {
        for (std::size_t i = 0; i < m_Size; ++i) {
            std::cout << m_Data[i];
        }
        std::cout << '\n';
    }

private:
    std::size_t m_Size;
    char* m_Data;
};
```

- No null terminator. `m_Size` says how many characters there are.
- Copying this object must not copy only the pointer. Two objects would then delete the same buffer.

## Step 2: copy constructor

```cpp
String(const String& other)
    : m_Size(other.m_Size), m_Data(new char[other.m_Size]) {
    std::cout << "Copied!\n";
    std::memcpy(m_Data, other.m_Data, m_Size);
}
```

`Entity` takes the name by const reference:

```cpp
class Entity
{
public:
    Entity(const String& name)
        : m_Name(name)
    {
    }

    void PrintName()
    {
        m_Name.Print();
    }
private:
    String m_Name;
};
```

Output:

```text
Created!
Copied!
Destroyed!
Cherno
```

What happened:

1. Temporary `String("Cherno")` allocates a buffer.
2. `m_Name` is copy-constructed from the temporary. Second allocation, characters copied.
3. Temporary is destroyed and deletes its buffer.

The copy is wasteful. The temporary is about to disappear. `m_Name` could take over its buffer.

## Step 3: move constructor

```cpp
String(String&& other) noexcept
    : m_Size(other.m_Size), m_Data(other.m_Data) {
    std::cout << "Moved!\n";
    other.m_Size = 0;
    other.m_Data = nullptr;
}
```

- `String&&` binds to a temporary or explicitly surrendered object.
- Move constructor steals the pointer. No allocation, no character copy.
- Move is implemented by hollowing out the original object: destination takes the buffer, source is left as an empty shell.
- Source must be left in a state its destructor can handle.
- Here source becomes empty: size `0`, data `nullptr`.
- `delete[] nullptr` is harmless.
- If `other.m_Data` were not nulled, the temporary's destructor would delete the buffer now owned by `m_Name`.

Copy constructor is like a deep copy. Move constructor is like a shallow copy, plus hollowing out the source.

- Deep copy: allocate a new buffer and copy the characters. Both objects own separate buffers.
- Shallow copy: copy only the pointer. Both objects would point to the same buffer.
- Move: copy the pointer, then set the source pointer to `nullptr`. Only the destination owns the buffer.

Without hollowing out the source, a shallow copy would cause both destructors to delete the same buffer.

## Question: what stops a shallow copy in the copy constructor?

Nothing in the language. This compiles:

```cpp
String(const String& other)
    : m_Size(other.m_Size), m_Data(other.m_Data)
{
}
```

Problem: both objects now contain the same pointer.

```text
a.m_Data ---+
            +---> [ C h e r n o ]
b.m_Data ---+
```

Both destructors run `delete[] m_Data`.

1. First destructor deletes the buffer.
2. Second destructor deletes the same buffer again.

Double-free. Undefined behaviour.

Copy constructor cannot hollow out the source to fix this:

```cpp
other.m_Data = nullptr;  // invalid: other is const
```

- Copy constructor: source must remain usable, so destination needs its own buffer. Deep copy.
- Move constructor: source may be hollowed out, so destination can take the existing buffer. Shallow copy of pointer, plus nulling source.

Class invariant for this owning `String`: each buffer has exactly one owner responsible for deleting it.

## Question: why were rvalue references needed?

Before rvalue references, constructor could not distinguish:

```cpp
String name("Cherno");
Entity entity(name);              // name must remain usable
```

from:

```cpp
Entity entity(String("Cherno"));  // temporary is about to disappear
```

Both arguments bind to:

```cpp
Entity(const String& name);
```

- `const String&` binds to existing object and temporary.
- Inside constructor, no way to know which caller supplied.
- `const` also prevents hollowing out the source.

Non-const lvalue reference does not solve it:

```cpp
Entity(String& name);
```

- Binds to `name`.
- Does not bind to temporary `String("Cherno")`.

Rvalue reference adds the missing distinction:

```cpp
Entity(const String& name);  // existing object: preserve it, deep-copy
Entity(String&& name);       // temporary or surrendered object: may hollow it out
```

Overload resolution:

```cpp
String name("Cherno");
Entity a(name);               // const String&: copy
Entity b(String("Cherno"));   // String&&: move
Entity c(std::move(name));    // String&&: move
```

Rvalue reference expresses: object is disposable, or owner has surrendered it, so its resources may be taken instead of copied.

Rvalue reference does not itself perform the move. It provides overload distinction and permission. Move constructor does shallow copy of pointer and hollows out source.

## Step 4: `Entity(String&&)` still copies

Add an rvalue-reference constructor to `Entity`:

```cpp
Entity(String&& name) : m_Name(name) {}
```

Output still contains `Copied!`, not `Moved!`.

Reason: `name` has a name. Inside the constructor, `name` is an lvalue.

- Parameter type `String&&`: caller gave a temporary or surrendered object.
- Expression `name`: refers to an existing object that lasts until the constructor returns.
- Therefore `m_Name(name)` selects the copy constructor.

## Step 5: cast, then `std::move`

Force the move with a cast:

```cpp
Entity(String&& name) : m_Name((String&&)name) {}
```

Now output:

```text
Created!
Moved!
Destroyed!
Cherno
```

One allocation. The temporary's buffer becomes `m_Name`'s buffer.

Replace the cast with `std::move`:

```cpp
Entity(String&& name) : m_Name(std::move(name)) {}
```

Same result.

Final `Entity` definition:

```cpp
class Entity
{
public:
    Entity(const String& name)
        : m_Name(name)
    {
    }

    Entity(String&& name)
        : m_Name(std::move(name))
    {
    }

    void PrintName()
    {
        m_Name.Print();
    }
private:
    String m_Name;
};
```

## `std::move`

- `std::move(x)` does not move anything.
- It casts `x` to an rvalue expression.
- That makes overload resolution select a move constructor or move assignment operator, if one exists.
- The selected constructor or assignment operator does the actual transfer.
- Meaning at the call site: I no longer need the contents of `x`; they may be taken.

Equivalent in this example:

```cpp
std::move(name)
static_cast<String&&>(name)
```

Prefer `std::move`:

- Type does not have to be repeated.
- Intention is clear.
- `const` is preserved. Moving from a `const` object normally selects the copy constructor instead.
- C-style cast can remove `const`, which is dangerous.

## Moved-from object

After a move:

- Destination owns the resource.
- Source is valid but its value is unspecified, unless the type promises more.
- Source can be destroyed.
- Source can be assigned a new value.
- Do not rely on the old contents.

In this `String`, moved-from state is specified by the implementation: hollowed out and empty.

For `std::string`, do not assume moved-from string is empty.

## When to write `std::move`

Write it at the last use of an object whose contents or ownership are being handed over.

```cpp
queue.push(std::move(payload));
```

`payload` had to exist first, for example to build and validate it. After this line, its contents are no longer needed.

Transferring sole ownership:

```cpp
auto owner = std::make_unique<Widget>();
auto new_owner = std::move(owner);
// owner is now null
```

Do not write `return std::move(local);` for a local variable. Returning the local already permits copy elision or moving. `std::move` can prevent copy elision.

Source for the following sections: [Back to Basics: Move Semantics - Ben Saks - CppCon 2025](https://www.youtube.com/watch?v=szU5b972F7E); [Back_To_Basics_Move_Semantics.pdf](https://github.com/CppCon/CppCon2025/blob/main/Presentations/Back_To_Basics_Move_Semantics.pdf)

## Value categories: lvalues and rvalues

Simplified lvalue/rvalue split:

- Lvalue: expression referring to an object with identity. Example: `n`, `x[i + 1]`, a named variable.
- Rvalue: expression producing a value or temporary. Examples: `1`, `'a'`, enumeration constant, function returning by value, `s1 + s2`.
- Non-modifiable lvalue: `const` object. It has an address, but cannot be assigned to.
- Lvalue used on the right of assignment undergoes lvalue-to-rvalue conversion: read the stored value.

Useful distinction:

- `const` object: cannot modify it, but can take its address.
- Ordinary rvalue such as `10`: cannot modify it and cannot take its address directly.

Modern C++ has finer value categories (`glvalue`, `prvalue`, `xvalue`), but the simplified split is enough for the copy/move overload choice here.

## Class rvalues

A class rvalue is an expression of class type that produces a temporary object rather than referring to a named, lasting object.

Ways to get one:

- Function returning a class object by value.
- Cast expression yielding a class type.
- Operator expression returning a class object by value.

```cpp
class T {
public:
    T(int);
    int f(int);   // non-const member function
};

T g(int);         // returns T by value

g(3);             // class rvalue: T returned by value
T(0);             // class rvalue: function-style cast / temporary construction
(T)0;             // class rvalue: C-style cast
static_cast<T>(0) // class rvalue: new-style cast
```

In the `String` example:

```cpp
String s1("abc");
String s2("def");
String s3(s1 + s2);   // s1 + s2 is a class rvalue
```

`s1` and `s2` are lvalues: named objects that remain usable. `s1 + s2` is a temporary `String` created only to carry the concatenated value into `s3`. Once `s3` is constructed, that temporary is destroyed. This is why its buffer can be taken over instead of copied.

Like other rvalues, a class rvalue cannot have its address taken directly:

```cpp
T* p = &T(42);   // error: T(42) is an rvalue
```

But a member function can be called on it, even a non-const one that modifies it:

```cpp
T(7).f(0);       // f may modify the temporary T
```

This looks contradictory: `f` needs a `this` pointer, so the temporary must have an address. The resolution is temporary materialisation: when a class rvalue is used in a way that requires an object, the compiler materialises a temporary object for it, with storage and an address. The temporary is destroyed at the end of the full expression, after `f` returns.

So a class rvalue is not "no object". It is a short-lived object with no name and no lasting identity. Because nobody can refer to it after the full expression, modifying it, or taking its resources, harms nobody.

Same mechanism when binding references:

```cpp
int&& ri = 3;   // temporary int materialised, ri binds to it
++ri;           // modifies that temporary
```

`const T&` can also bind to a converted value by materialising a temporary:

```cpp
const double& rd = 1;  // int converted to double temporary
```

Rvalue reference to `const`, such as `const String&&`, still binds only to rvalues, but usually is not useful for move semantics because the source cannot be hollowed out.

## Classification: non-destructive copy vs destructive copy

- Copy constructor / copy assignment: **non-destructive copy**. Source keeps its value.
- Move constructor / move assignment: **destructive copy**. Destination takes the resource; source is left hollowed out or otherwise changed.

This is the same point as deep copy vs shallow copy plus hollowing out, stated in terms of what happens to the source.

## Why not implement stealing with `String&`?

A stealing constructor could be written with a non-const lvalue reference:

```cpp
String(String& other)
    : m_Size(other.m_Size), m_Data(other.m_Data) {
    other.m_Size = 0;
    other.m_Data = nullptr;
}
```

Problem: an ordinary-looking copy would empty the named source.

```cpp
String s1("867-5309");
String s2(s1);   // s1 is now empty
```

That surprise is what rvalue references avoid. Overload resolution moves only from a temporary or an explicitly surrendered object; a named object is copied unless `std::move` says otherwise.

## Move assignment

Move construction creates a new object. Move assignment overwrites an existing object, so the destination's old resource must be released first.

```cpp
String& operator=(String&& other) noexcept {
    if (this != &other) {
        delete[] m_Data;
        m_Size = other.m_Size;
        m_Data = other.m_Data;
        other.m_Size = 0;
        other.m_Data = nullptr;
    }
    return *this;
}
```

Points:

- Delete destination's old buffer before taking source's buffer, otherwise it leaks.
- Hollow out source after taking its buffer.
- Return `String&`, an lvalue reference to the destination, matching ordinary assignment.
- Self-move check prevents this simple implementation from deleting its own buffer and then taking the dangling pointer.

Guideline: if a class declares one move operation, declare both move constructor and move assignment. Having only one is possible, but usually leaves an inconsistent interface.

## Built-in types gain nothing

For `int`, pointers, and other built-in types, moving is just copying the value. There is no separate owned resource to transfer, so there is no performance gain.

Move semantics matter for resource-owning class types: strings, containers, `unique_ptr`, file handles, and similar RAII types.

## `swap`: named objects do not move by themselves

Motivating example: swapping two expensive objects.

Copy version:

```cpp
template <typename T>
void swap(T& x, T& y) {
    T temp(x);   // copy construct
    x = y;       // copy assign
    y = temp;    // copy assign
}
```

Even if `T` has move operations, this still copies. `x`, `y`, and `temp` have names, so the expressions are lvalues. The compiler cannot assume their contents may be taken.

Move version:

```cpp
template <typename T>
void swap(T& x, T& y) {
    T temp(std::move(x));
    x = std::move(y);
    y = std::move(temp);
}
```

Each `std::move` is safe here because the source is overwritten immediately afterwards, or, for `temp`, not needed after the last line.

If `T` has no move operations, `std::move` does not create them. Overload resolution falls back to copying where copying is available.

## Return expressions: implicitly movable

A local object or function parameter in a return statement is implicitly movable:

```cpp
String make_string() {
    String temp;
    return temp;   // no std::move needed
}
```

The compiler first tries copy elision. If elision does not happen, `temp` is treated as movable because this is its last use.

Writing this is worse:

```cpp
return std::move(temp);
```

`std::move(temp)` is no longer just the name of the local object, so named return value optimisation (NRVO) cannot apply. The compiler must move-construct the return value instead of constructing `temp` directly in the return location.

C++17 made elision mandatory for prvalues of the same type. NRVO for a named local remains permitted, not required, though compilers commonly do it.

Function parameters are implicitly movable in `return`, but they are not eligible for NRVO because their storage is chosen by the caller.

## Moved-from object: what may be assumed

Do not rely on the value of a moved-from object unless the type specifies it.

Safe assumptions for standard-library types:

- It can be destroyed.
- It can be assigned a new value.
- Operations with no preconditions on its value can be used.

Printing it as if it still held the old value is a bug. For this `String`, the moved-from state is specified: empty shell, size `0`, data `nullptr`.

## Still to cover

- Why move operations should usually be `noexcept`.
- Copy elision beyond return expressions.
- Rule of Five and Rule of Zero.
- Perfect forwarding and `std::forward`.
