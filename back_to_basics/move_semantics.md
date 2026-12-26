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

## Still to cover

- Why move operations should usually be `noexcept`.
- Copy elision beyond return expressions.
- Rule of Five and Rule of Zero.
- Perfect forwarding and `std::forward`.
