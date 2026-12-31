# Move semantics

## TL;DR

- **`std::move` is only a cast. The overloads can move if they exist.**
- **Temporary objects are picked up by default using move operations.**
- **Only if we have an object *we* no longer want to use we can say `std::move`.**
- **Move semantics is nothing else than an additional overload that is allowed and expected to steal data from a source object.**

Source: [Back to Basics: C++ Move Semantics - Andreas Fertig - CppCon 2022](https://youtu.be/knEaMpytRMA)

## Move or duplicate

Copying a resource means making a second one. Moving it means handing over the existing one.

Here `dst` and `src` point to the owning `char*` members of two objects. Copy allocates a new buffer and duplicates the contents:

```cpp
void Copy(char** dst, char** src, size_t size)
{
    *dst = new char[size];
    memcpy(*dst, *src, size);
}
```

Move transfers the existing buffer and hollows out the source:

```cpp
void Move(char** dst, char** src)
{
    *dst = *src;
    *src = nullptr;
}
```

- Copy: new allocation, contents duplicated, both objects own separate buffers.
- Move: no allocation, no contents copied. Destination takes the pointer; source is left as `nullptr`.
- The `*src = nullptr` line is the hollowing out. Without it, both objects would own the same buffer and both destructors would delete it.
- Like moving house: copy buys new furniture for the new house; move carries the same sofa across and leaves the old house empty.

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

### Lvalue/rvalue is a property of an expression, not of an object

Simplest case:

```cpp
int f() { return 42; }

int x = f();
```

- Expression `x` is an lvalue: it names an object that persists.
- Expression `f()` is an rvalue: it produces the value `42`, but does not name an object that can be referred back to.

```cpp
f() = 7;   // error
&f();      // error
```

Change only the type:

```cpp
my_string g() { return my_string("hello"); }

my_string s = g();
```

Same shape:

- Expression `s` is an lvalue.
- Expression `g()` is an rvalue.

Difference: a `my_string` value is carried by an object. When the caller needs that object — to bind a reference to it, call a member function on it, or move from it — a temporary object is materialised to hold it.

A function returning by value therefore creates an rvalue at the call site.

| Return type | Call expression | Meaning |
|---|---|---|
| `T&` | lvalue | refers to an existing object |
| `T&&` | rvalue | refers to an existing object somewhere; that object must outlive the call |
| `T` | rvalue | produces a new value; no pre-existing object needed |

This is why `operator+` returns by value:

```cpp
my_string operator+(const my_string& s1, const my_string& s2)
{
    my_string result = /* concatenation */;
    return result;
}
```

Inside the function, `result` is a named local, so the expression `result` is an lvalue there. The return type is `my_string`, so what crosses the function boundary is a value, and at the call site `s1 + s2` is an rvalue expression.

Because it is an rvalue, it can bind to `my_string&&`, the parameter type of the move constructor and move assignment:

```cpp
my_string s3 = s1 + s2;   // move constructor selected, or transfer elided
s3 = s1 + s2;             // move assignment selected
```

Returning `my_string&&` would not do this. An rvalue reference does not own or carry an object; it only refers to an object that must live somewhere else and may be hollowed out. Returning an rvalue reference to the local `result` would dangle when `result` is destroyed at return.

- Return by value: "here is a new thing, do what you like with it."
- Return by reference: "here is that existing thing over there."

A new thing with no name and no lasting identity is what an rvalue is.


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

## Lvalue references and temporaries

What C++03 called simply a reference, C++11 calls an lvalue reference, to distinguish it from the new rvalue reference. Lvalue references otherwise behave as before.

### Ordinary lvalue reference: lvalue of the right type only

A pointer to `T` can point only to an lvalue of type `T`. An lvalue reference to `T` likewise binds only to an lvalue of type `T`.

```cpp
int* pi = &3;    // error: cannot take address of rvalue 3
int& ri = 3;     // error: cannot bind int& to rvalue 3

int i;
double* pd = &i; // error: cannot convert int* to double*
double& rd = i;  // error: cannot bind double& to int lvalue
```

Two separate restrictions:

- Value category: must be an lvalue.
- Type: must be `T`, not merely convertible to `T`.

### Exception: lvalue reference to `const`

An lvalue reference to `const T` can bind to an expression that is an rvalue, or has a type other than `T`, provided that expression can be converted to `T`.

```cpp
const T& r = e;   // e need not be an lvalue of type T
```

Mechanism: the compiler materialises a temporary object of type `T` holding the converted value, then binds the reference to that temporary.

```cpp
const double& rd = 1;
```

Steps:

1. Convert `1` from `int` to `double`.
2. Materialise a temporary `double` holding `1.0`.
3. Bind `rd` to that temporary.
4. Destroy the temporary when execution leaves the scope containing `rd`. Its lifetime is extended to match the reference.

The compiler may compute this at compile time and may not reserve storage for the reference itself. The temporary is the semantic model; the generated code need not contain it literally.

### No unnecessary temporary

If a suitable object already exists, the reference binds directly to it. No copy is invented.

```cpp
int i;
const int& ri = i;   // ri binds directly to i
```

So `const T&` has two modes:

- Argument is an lvalue of type `T`: bind directly to that object.
- Argument is an rvalue or needs conversion: materialise a temporary `T`, bind to that.

This is why a copy constructor taking `const String&` accepts both a named `String` and a temporary `String`. It also explains the limitation: inside the constructor, the two cases look the same, and `const` forbids hollowing out the source in either case.

## Rvalue references and temporaries

An rvalue reference is written with `&&`:

```cpp
int&& ri = 10;
double&& f(int&& ri);   // rvalue references as parameter and return types
```

### Bind only to rvalues

Rvalue references bind only to rvalues. This holds even for rvalue reference to `const`:

```cpp
int n = 10;
int&& ri = n;          // error: n is an lvalue
const int&& rj = n;    // error: n is an lvalue
const int&& rk = 20;   // OK: 20 is an rvalue
```

This is the new distinction C++11 added. Before rvalue references, `const T&` bound both to a named object that had to remain usable and to a temporary about to disappear, so a constructor could not tell the two cases apart and could hollow out neither source. `T&&` identifies the second case: a temporary, or an object explicitly surrendered with `std::move`, whose resources may be taken.

### Binding materialises a temporary

Binding an rvalue reference to an rvalue triggers temporary materialisation, as with a class rvalue used as an object:

```cpp
int&& ri = 3;   // temporary int materialised, ri binds to it
++ri;           // OK: ri is a named lvalue referring to that temporary
```

Steps:

1. The rvalue `3` is a value, not yet an object with storage.
2. Binding `ri` to it materialises a temporary `int` holding `3`.
3. `ri` refers to that temporary.
4. The temporary's lifetime is extended to match `ri`'s scope, as with `const T&`.

Because the reference is to non-`const`, the temporary can be modified through it. For a class type, that is what permits a move constructor to hollow out its source: take the buffer, then set the source's pointer to `nullptr` and its size to `0`.

### A named rvalue reference is an lvalue

Once bound, the reference has a name, and using that name is an lvalue expression:

```cpp
void take(my_string&& s)
{
    my_string t = s;             // copies: s is an lvalue here
    my_string u = std::move(s);  // moves: std::move casts s back to rvalue
}
```

The parameter type `my_string&&` controlled what could be passed in. It does not make every later use of `s` an rvalue. Moving from it again requires `std::move`.

### Rvalue reference to `const`

```cpp
const my_string&& r = my_string("hello");   // binds: rvalue
```

`const T&&` still binds only to rvalues, but usually is not useful for move semantics: the source is disposable, yet `const` prevents taking its resources. Overload resolution will prefer `const T&` or `T&&` in the cases that matter, so `const T&&` parameters are rare.

### Temporaries and lifetime

A temporary created for a full expression is destroyed at the end of that full expression, unless its lifetime is extended by binding it directly to a reference:

```cpp
my_string s = s1 + s2;
// temporary from s1 + s2 lives until the semicolon;
// s move-constructs from it first, or the transfer is elided

const my_string& r = s1 + s2;
// temporary's lifetime extended to r's scope

my_string&& rr = s1 + s2;
// temporary's lifetime extended to rr's scope; rr may be moved from
```

Lifetime extension applies to the temporary bound directly to the reference. It does not rescue a reference returned from a function, or a reference to a member of a temporary:

```cpp
const char& c = my_string("hello")[0];   // dangling: temporary dies at semicolon
```

### Binding summary

| Declaration | Binds to lvalue `T` | Binds to rvalue / convertible |
|---|---|---|
| `T&` | yes | no |
| `const T&` | yes, directly | yes, via materialised temporary |
| `T&&` | no | yes, rvalues only |
| `const T&&` | no | yes, rvalues only |

Overloading on `const T&` and `T&&` therefore separates the two cases that `const T&` alone merges: preserve the source, or take from it.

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

## `std::move`: what happens to an rvalue inside a function

A function taking an rvalue-reference parameter receives an rvalue:

```cpp
void take(my_string&& s);

take(my_string("hello"));   // argument is an rvalue
```

Inside the function, however, the parameter has a name, and using that name is an lvalue expression:

```cpp
void take(my_string&& s)
{
    my_string a = s;             // copy constructor: s is an lvalue here
    my_string b = std::move(s);  // move constructor: cast back to rvalue
}
```

The parameter type `my_string&&` controlled what could be passed in: only an rvalue, meaning a temporary or an explicitly surrendered object. It does not make every later use of `s` an rvalue. Value category is a property of the expression, and a name is an lvalue expression.

This is deliberate. Inside the function, `s` may be used several times. The compiler cannot know which use is the last one, so it cannot decide on its own when hollowing out the object becomes safe. The programmer marks that point explicitly with `std::move`.

Same pattern in a constructor:

```cpp
class Entity {
    my_string m_Name;
public:
    Entity(my_string&& name)
        : m_Name(name)              // copies: name is an lvalue
    {
    }

    Entity(my_string&& name)
        : m_Name(std::move(name))   // moves
    {
    }
};
```

### What `std::move` does

`std::move` does not move anything. It is a cast to an rvalue reference:

```cpp
template <typename T>
constexpr std::remove_reference_t<T>&& move(T&& t) noexcept
{
    return static_cast<std::remove_reference_t<T>&&>(t);
}
```

No bytes are copied, no buffer is transferred, nothing is hollowed out. The move constructor or move assignment selected afterwards does that work. `std::move` only gives permission: "the contents of this object are no longer needed and may be taken."

`remove_reference_t` is needed because `T` deduces differently for lvalue and rvalue arguments:

```cpp
my_string s;
std::move(s);              // T deduces to my_string&
std::move(my_string());    // T deduces to my_string
```

If the return type were simply `T&&`, the first case would give `my_string& &&`, which collapses to `my_string&` — an lvalue reference. Stripping the reference first, then adding `&&`, gives `my_string&&` in both cases.

`const` is preserved, because `remove_reference` removes only the reference:

```cpp
const my_string cs;
std::move(cs);   // returns const my_string&&
```

`const my_string&&` cannot bind to the move constructor's `my_string&&` parameter, since that would drop `const`. Overload resolution falls back to the copy constructor's `const my_string&`. Moving from a `const` object therefore usually copies.

### When to write it

Write `std::move` at the last use of an object, when handing its contents or ownership to something else:

```cpp
queue.push(std::move(payload));   // payload validated, now surrendered
```

Do not write it where the expression is already an rvalue, and do not write it on a return of a local variable:

```cpp
my_string make()
{
    my_string result = /* ... */;
    return result;            // elision, or move as fallback
    // return std::move(result);   // can prevent elision
}
```

If the type has no move operations, `std::move` falls back to copying: the rvalue binds to `const T&` and the copy constructor runs.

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

## Return expressions: the exception

General rule: a named object is an lvalue expression, so using it copies, and moving from it requires `std::move`. A return expression naming a local object or function parameter is the exception. It is implicitly movable: overload resolution treats it as an rvalue for selecting the constructor that initialises the return value, even though the name itself is an lvalue expression everywhere else.

Reason: the compiler knows this is the object's last use. After `return`, the local is destroyed, so hollowing it out harms nobody. No explicit permission is needed because there is no later use to protect.

This exception is what makes returning by value work for `operator+`:

```cpp
my_string operator+(const my_string& s1, const my_string& s2)
{
    my_string result = /* concatenation */;
    return result;   // implicitly movable: no copy, no std::move needed
}
```

Chain:

1. `result` is a named local, normally an lvalue.
2. In the return expression, it is implicitly movable.
3. The return type is `my_string`, by value, so at the call site `s1 + s2` is an rvalue expression.
4. That rvalue binds to `my_string&&`, selecting move construction or move assignment in the caller, unless the transfer is elided entirely.

Returning `my_string&&` instead would break step 3. An rvalue reference carries no object; it only refers to one that must live somewhere else. The only candidate is the local `result`, which is destroyed as the function returns, so the reference would dangle. Return by value is not a weaker substitute for returning an rvalue reference. It is the mechanism that produces the rvalue, and the return-expression exception is what lets the local feed into it without copying.

A local object or function parameter in a return statement is implicitly movable:

```cpp
String make_string() {
    String temp;
    return temp;   // no std::move needed
}
```

The compiler first tries copy elision. If elision does not happen, `temp` is treated as movable because this is its last use.

### NRVO: neither a copy nor a move

"Implicitly movable" does not tell the whole story. For a named local, the compiler may apply **named return value optimisation (NRVO)** and arrange the return so that it involves neither a copy nor a move.

Suppose the caller writes:

```cpp
my_string s = g(3);
```

The ordinary picture has separate objects:

```text
temp inside g  ->  return value  ->  s in the caller
```

That picture suggests `temp` must be copied or moved into the return value, perhaps followed by another move into `s`.

NRVO removes the intermediate objects. The caller can secretly pass `g` the address of the storage reserved for `s`. When `g` creates `temp`, it constructs `temp` directly in that storage:

```text
storage for s
+------------------------------+
| temp, while g is running     |
| s, after g returns           |
+------------------------------+
```

It is the same object in the same place throughout. Inside `g`, the name for it is `temp`; after `g` returns, the caller calls it `s`. At `return temp;`, there is therefore nothing to copy and nothing to move: the object is already where the caller wants the result.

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

Source: [Back to Basics: C++ Move Semantics - Andreas Fertig - CppCon 2022](https://youtu.be/knEaMpytRMA)

## Move in C++ is non-destructive

Two kinds of move exist across languages:

- **Destructive move**: after the move, the source object is destroyed and cannot be touched again. There is no moved-from state to reason about.
- **Non-destructive move**: the source object lives on under the ordinary lifetime rules — until the end of the full expression for a temporary, or the end of its scope for a named object.

C++ has the non-destructive kind. That is why the moved-from state is a question at all: the object is still there, so its invariants must still hold and it must at least be safely destroyable. The advantage is that the move itself can be a constant-time operation — swapping pointers and sizes — with the source's destruction deferred to whenever its lifetime ends, instead of paying for deallocation inside the move.

A practical way to avoid moved-from reasoning is to treat moved-from objects as if the move were destructive: do not use them again, except to destroy them or assign a new value. Reuse a moved-from object only where measurement shows it pays.

## Move is nothing special: one more overload

Move semantics is a performance optimisation, not a correctness feature. The mechanism is ordinary function overloading. Start with the two familiar overloads:

```cpp
void fun(std::vector<int>& by_ref);        // caller keeps using it; may modify
void fun(const std::vector<int>& by_cref); // caller keeps using it; read-only
```

A temporary argument, `fun({3, 5, 6})`, selects the `const&` overload, because a `const` lvalue reference binds to temporaries. That is correct, but it throws away an opportunity: the temporary will be destroyed at the end of the full expression, so nobody needs its contents preserved. Adding a third overload captures exactly that case:

```cpp
void fun(std::vector<int>&& by_rvalue_ref); // temporary: contents may be taken
```

Now `fun(v)` selects `&`, `fun(cv)` selects `const&`, and `fun({3, 5, 6})` selects `&&`. Nothing else changed. The `&&` parameter must be modifiable — not `const` — because taking the contents means modifying the source: hollowing it out. A `const T&&` parameter cannot be moved from and is nearly useless.

### Triggering the rvalue overload

The three overloads side by side, each printing which one was selected:

```cpp
void Fun(std::vector<int>& byRef)
{
    std::cout << "byRef\n";
}

void Fun(const std::vector<int>& byConstRef)
{
    std::cout << "byConstRef\n";
}

void Fun(std::vector<int>&& byRvalueRef)
{
    std::cout << "byMoveRef\n";
}
```

A named vector is an lvalue, so it does not select the rvalue overload by itself. Casting it to an rvalue reference surrenders it:

```cpp
void Use()
{
    std::vector v{2, 3, 4};

    Fun(static_cast<std::vector<int>&&>(v));
}
```

Output:

```text
byMoveRef
```

- `Fun(v)` selects `byRef`: named, modifiable object.
- `Fun(cv)` for a `const` vector selects `byConstRef`: named, read-only object.
- `Fun(std::vector<int>{2, 3, 4})` selects `byMoveRef`: temporary, contents may be taken.
- `Fun(static_cast<std::vector<int>&&>(v))` selects `byMoveRef`: named object explicitly surrendered. This cast is what `std::move(v)` spells.
- The cast itself moves nothing and hollows out nothing. It only makes overload resolution select the `&&` overload; what that function then does with the contents is up to its body.

The same overload pattern, applied to constructors and assignment operators, is all move semantics is:

- copy constructor `T(const T&)` vs move constructor `T(T&&)`;
- copy assignment `operator=(const T&)` vs move assignment `operator=(T&&)`.

## Move vs copy, and move as a partial swap

Copying duplicates the resource: a new allocation, every element copied, the source unchanged. Moving transfers the resource: the destination takes over the source's buffer and bookkeeping, and the source is left as an empty shell. The cost of a move does not grow with the amount of data; the cost of a copy does.

Only types that own something transferable profit. A class holding a heap buffer, a file descriptor or a socket handle can hand it over. A class holding only plain values — two `int`s, say — has nothing to transfer, and moving it costs the same as copying it. Even `std::string` profits only when its characters live on the heap; a short string stored inside the object (small-string optimisation) is copied character by character either way.

Implementing a move is a partial swap: take the source's members, then reset the source to a valid empty state.

```cpp
struct Buffer {
    char* data = nullptr;
    std::size_t size = 0;

    Buffer(Buffer&& other) noexcept
        : data(other.data), size(other.size) {
        other.data = nullptr;   // hollow out the source
        other.size = 0;
    }
    // ...
};
```

Every member and every base class must be moved, not copied. In a member initializer list, a named member of the source is an lvalue, so each one needs its own `std::move`:

```cpp
struct Base {
    std::string b;
};

struct Derived : Base {
    std::string d;

    Derived(Derived&& other) noexcept
        : Base(std::move(other))          // move the base subobject
        , d(std::move(other.d)) {}        // move the member

    Derived& operator=(Derived&& other) noexcept {
        Base::operator=(std::move(other));
        d = std::move(other.d);
        return *this;
    }
};
```

Forgetting `std::move` on a member silently copies that member. The code still compiles and behaves correctly; it is just slower, which makes this an easy performance bug to ship.

## Rules for `std::move`

`std::move` does not move anything; it is a cast to an rvalue reference that permits a move operation to be selected. Most of the time it should not be written at all, because temporaries are already rvalues and locals in a return statement are implicitly movable. The cases where writing it is wrong or pointless:

- **On a return value**: `return std::move(temp);` prevents named return value optimisation and can force a move where elision would have done nothing. Write `return temp;`.
- **On a temporary**: `fun(std::move(Widget{}))` adds nothing; the temporary is already an rvalue.
- **On a `const` object**: `std::move` preserves `const`, so the result binds to the copy constructor, not the move constructor. It looks like a move and performs a copy.
- **Before the last use**: after `sink(std::move(payload))`, `payload` is in a valid but unspecified state. Moving from a named object is a promise that its old value is no longer needed.

The remaining legitimate use is the one from earlier sections: handing over a named object at its last use, where the receiving side has a move operation to select.

## Forwarding references and `std::forward`

`T&&` does not always mean rvalue reference. In a function template where `T` is deduced from the argument, `T&&` is a **forwarding reference** and binds to lvalues as well as rvalues:

```cpp
template <typename T>
void relay(T&& arg);   // forwarding reference: T is deduced

void relay(Widget&& arg);  // rvalue reference: Widget is fixed, nothing deduced
```

The same applies to `auto&&` in a generic lambda. It does not apply when `T` is already known — a member function of a class template, `std::vector<T>&&`, or a `const T&&` are ordinary rvalue references.

Deduction records what the caller passed, through **reference collapsing**: when references combine, any `&` in the combination makes the result `&`; only `&&` combined with `&&` stays `&&`.

| Caller passes | `T` deduced as | Parameter type after collapsing |
|---|---|---|
| lvalue `Widget` | `Widget&` | `Widget&` |
| rvalue `Widget` | `Widget` | `Widget&&` |

Inside `relay`, the parameter `arg` has a name, so the expression `arg` is an lvalue either way. Passing it on plainly would always copy. `std::move(arg)` would always move — including when the caller passed an lvalue they still own. `std::forward<T>(arg)` restores the caller's original category:

```cpp
struct Widget {
    std::string name;
};

void sink(Widget&&);       // may take the contents
void sink(const Widget&);  // read-only

template <typename T>
void relay(T&& arg) {
    sink(std::forward<T>(arg));
}

Widget w{"x"};
relay(w);               // T = Widget&  -> forwards as lvalue -> const& overload
relay(Widget{"y"});     // T = Widget   -> forwards as rvalue -> && overload
relay(std::move(w));    // T = Widget   -> forwards as rvalue -> && overload
```

This is **perfect forwarding**: a wrapper passes its argument on exactly as it received it. It is the mechanism inside `std::make_unique`, `emplace_back` and similar factory and container functions, which must construct an object from arguments without copying lvalues or failing to move rvalues.

Rule of thumb:

- `std::move` for a named object you own and are finished with.
- `std::forward<T>` for a forwarding-reference parameter, and only there. Using `std::forward` outside that context, or `std::move` on a forwarding reference, breaks the caller's expectation in one direction or the other.

## `noexcept` move operations and the standard library

A move operation should be declared `noexcept` whenever it genuinely cannot throw — the common case, since moving is usually swapping pointers and sizes. This is not decoration; standard-library containers change behaviour based on it.

When a `std::vector` grows, it allocates a new buffer and transfers the elements. If transferring element 50 of 100 threw, the old buffer would hold 49 moved-from husks and the operation could not be rolled back. To keep its strong exception guarantee, `vector` therefore copies elements during reallocation unless the move constructor is known not to throw. The mechanism is `std::move_if_noexcept`: it casts to an rvalue reference only if the move constructor is `noexcept` (or the type cannot be copied at all), and otherwise casts to `const&`, selecting the copy.

So a custom type with a throwing — or merely unmarked — move constructor is silently copied by containers, losing the performance move semantics was for. Mark move construction and move assignment `noexcept` when they cannot throw, and check the result with a trait rather than by eye:

```cpp
struct Buffer {
    std::string data;
    Buffer() = default;
    Buffer(Buffer&&) noexcept = default;
    Buffer& operator=(Buffer&&) noexcept = default;
};

static_assert(std::is_nothrow_move_constructible_v<Buffer>);
```

The same caution applies to `std::initializer_list`: its elements are `const`, so constructing a container from an initializer list copies the elements even if they were temporaries. `std::vector<Widget> v{Widget{}};` copies; `v.push_back(Widget{});` and `v.emplace_back(...)` move or construct in place.

## When special members are lost

Move operations are generated only under conditions, and small declarations remove them silently:

- Declaring a copy constructor or copy assignment suppresses generation of both move operations. Rvalues then fall back to copying.
- Declaring a move constructor or move assignment deletes the copy operations.
- Declaring a destructor — including `~T() = default;` — suppresses generation of both move operations. `= default` on the destructor does not bring them back; the move operations must be defaulted explicitly as well, and once they are, the copy operations need the same treatment if copying is still wanted.
- `std::is_move_constructible_v<T>` does not prove a move constructor exists: it is also true when copying is possible, because an rvalue can bind to `const T&`. It tests "can be constructed from an rvalue", by move or by copy.

This is the practical content of the Rule of Zero and the Rule of Five. Prefer the Rule of Zero: compose members that manage themselves (`std::string`, `std::vector`, `std::unique_ptr`) and declare none of the five special members, so the generated ones are correct and `noexcept` where the members are. If a class manages a resource directly and needs any of destructor, copy constructor, copy assignment, move constructor or move assignment, decide all five deliberately — define, `= default`, or `= delete` each one.

A related trap: a user-declared special member is not the same as a user-defined one. `= default` still counts as user-declared for the generation rules above, even though the compiler writes the body.

## Ref-qualifiers: moving out of a temporary `*this`

Member functions can be overloaded on whether the object they are called on is an lvalue or an rvalue, using ref-qualifiers after the parameter list:

```cpp
struct Buffer {
    std::string data;

    const std::string& get() const& { return data; }        // named object: lend
    std::string get() && { return std::move(data); }         // temporary: take
};

Buffer b;
b.data = "hi";
const std::string& ref = b.get();          // & overload: no copy, b intact
std::string taken = std::move(b).get();    // && overload: contents moved out
```

Without the `&&` overload, calling `get()` on a temporary would copy the member out of an object about to be destroyed. With it, the member is moved. The same applies to assignment operators: an `&&`-qualified assignment can be deleted to forbid assigning to a temporary, `Buffer& operator=(const Buffer&) && = delete;`, catching a class of meaningless statements at compile time.

Ref-qualifiers are a last-drop optimisation: they matter when a member is expensive to copy and the object is known to be a temporary. They are not needed for ordinary correctness.

## Implicit move

Some contexts move without `std::move` being written, because the object is known to be at its last use:

- Returning a local variable or parameter by value: implicitly movable, with copy elision tried first.
- Throwing a local exception object, and catching by value, follow the same pattern.
- Since C++20, returning a parameter or a member-access expression in some cases is also implicitly movable; the safe habit is unchanged — do not write `std::move` in a return statement, and let elision or the implicit move happen.

## Move semantics checklist

- Move is an optimisation: a third overload, `T&&`, beside `T&` and `const T&`. The parameter must be modifiable.
- C++ move is non-destructive. The moved-from object lives on, valid but unspecified; treat it as destroyed unless reuse is measured to pay.
- Only types owning a transferable resource profit. Moving plain values costs what copying costs.
- Move every member and base class; a forgotten `std::move` in an initializer list silently copies.
- Do not write `std::move` on return values, on temporaries, or on `const` objects. Write it at the last use of a named object.
- `T&&` with deduced `T` is a forwarding reference. Forward it with `std::forward<T>`; never `std::move` it.
- Mark move operations `noexcept` when they cannot throw, or containers will copy instead of move. Verify with `std::is_nothrow_move_constructible_v`.
- Watch the generation rules: a declared destructor, even `= default`, removes the generated move operations.
- Prefer the Rule of Zero; if any of the five special members is needed, decide all five.
- Use ref-qualifiers where a temporary's contents can be taken instead of copied.


## Still to cover

- Copy elision beyond return expressions.
