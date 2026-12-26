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

## Still to cover

- Move assignment operator.
- Why move operations should usually be `noexcept`.
- Copy elision.
- Rule of Five and Rule of Zero.
- Perfect forwarding and `std::forward`.
