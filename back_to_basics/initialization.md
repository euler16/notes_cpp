# Initialization

Source: [Back to Basics: Initialization in C++ - Ben Saks - CppCon 2023](https://www.youtube.com/watch?v=_23qmZtDBxg). Slides repository: [CppCon/CppCon2023](https://github.com/CppCon/CppCon2023) — no initialization slide deck is present in its `Presentations/` folder, so these notes follow the video.

Opening question: which constructor does each statement invoke?

```cpp
T t1(1, 2, 3);
T t2{4, 5, 6};
T t3 = t2;
```

Depending on `T`, the first two may invoke the same constructor or different constructors. The form of initialization, and the context, decide.

## Rules inherited from C

C has two broad categories:

- **Scalars**: simple values with no internal structure — integers, characters, floating-point, pointers, enums.
- **Aggregates**: made of smaller pieces — arrays and structs. A struct with one field, or an array of one element, is still an aggregate. Unions are not technically aggregates in C, but follow similar rules; in C++ a union can be an aggregate.

C does not label the forms of initialization the way C++ does. C++ needs the terms because it has more rules.

### Scalar initialization

```c
int x = 3;
```

In C++ terminology this is copy-initialization.

### Aggregate initialization

Brace-enclosed list; each element initializes the next field or array element in order:

```c
struct widget {
    int id;
    double price;
};

widget w1 = {1000, 6.5};
```

- A union can be initialized this way with a single value, which initializes its first declared member.
- If the list stops before covering all members/elements, the remaining ones are zero-initialized.

### Copy-initialization of structs and unions

```c
widget w2 = w1;   // copy from a compatible type, usually the same type
```

- Applies to structs and unions only. Neither C nor C++ allows copy-initializing an array.

### No explicit initializer

Depends on storage duration:

- Static or thread storage duration (`static`, `thread_local`, namespace scope): zero-initialized. Scalars get `0`, aggregates get all-zero members, pointers get null — whatever the platform's null pointer representation is.
- Automatic storage duration (ordinary local): left uninitialized, with an indeterminate value. Reading it is generally undefined behaviour.

## Why C++ needed new rules

- C++ distinguishes storage from lifetime: an object's lifetime begins once it has been initialized. C has no equivalent distinction.
- Class types have invariants that initialization must establish.

Example string representation:

```cpp
class demo_str {
    std::size_t stored_length;
    char* actual_str;   // dynamically allocated, null-terminated
    // ...
};
```

Invariant: `stored_length` is one less than the size of the array `actual_str` points to. Aggregate initialization would let a user break it directly:

```cpp
demo_str ds{5, nullptr};   // length 5, no characters: invariant broken
```

With aggregate initialization the user controls the values, so the class author cannot enforce anything. Constructors fix this: the author decides what construction does, and writes constructors so the invariant always holds.

Rule: a class with user-declared constructors is not an aggregate and does not support aggregate initialization.

### Aggregate definition

C++03: no user-declared constructors, no private or protected non-static data members, no base classes, no virtual functions.

C++20 (with changes in between):

- No user-declared or inherited constructors.
- No private or protected direct non-static data members.
- No virtual, private or protected base classes. Public base classes are allowed.
- No virtual functions.

## Direct-initialization

Constructor arguments in parentheses:

```cpp
demo_str ds1("Hello", 5);
demo_str ds2(ds1);          // invokes the copy constructor
```

- Also occurs in a member initializer list:

```cpp
C::C() : ds("James") {}     // ds is direct-initialized
```

- Extended to scalar types, so built-in and class types look alike. Not possible in C:

```cpp
int x(5);
double y(3.5);
```

- Aggregates did not support direct-initialization until C++20 (see the end).

Note `ds2(ds1)` above: it invokes the copy constructor, but it is still direct-initialization, not copy-initialization. The form decides the name, not which constructor runs.

## Copy-initialization

Initializer given with `=`:

```cpp
demo_str ds3 = ds1;
```

- Invokes a constructor — here the copy constructor — not `operator=`, even if the class overloads it.
- Also occurs when:
  - passing an argument by value,
  - returning by value,
  - throwing an exception,
  - catching an exception by value.

### Initialization vs assignment

- Initialization gives an object its initial state, at creation. With `=` or parentheses, it invokes a constructor.
- Assignment overwrites an existing object and invokes `operator=`:

```cpp
ds1 = ds3;   // ds1 already exists: copy assignment
```

Assignment may first have to clean up existing state, such as freeing memory held for the previous value. Initialization has no previous state to clean up.

### Nested initialization: members may use a different form

Initializing an object can involve a different form of initialization for its members:

```cpp
demo_str::demo_str(const demo_str& other)
    : stored_length(other.stored_length),   // direct-initialized
      actual_str(/* ... */)                 // direct-initialized
{
}
```

The members are direct-initialized regardless of how the `demo_str` itself was initialized — the same copy constructor serves both `ds2(ds1)` and `ds3 = ds1`.

Mixed mode the other way: brace-initializing an aggregate copy-initializes each element:

```cpp
struct widget {
    int id;
    demo_str ds;
};

widget w1 = {1000, "Spock"};   // w1 aggregate-initialized;
                               // id and ds copy-initialized
```

Speaking precisely about which initialization is meant matters when reading compiler errors.

### Why the direct/copy distinction matters: converting constructors

A non-`explicit` constructor can be a converting constructor: the compiler may use it automatically for an implicit conversion to the class type. Usually single-argument, but in modern C++ multi-argument constructors can convert too, in list-initialization contexts.

```cpp
class demo_str {
public:
    demo_str(const char* str);   // converting constructor
    // ...
};

void f(demo_str ds);   // parameter copy-initialized

f("McCoy");            // OK: array decays to pointer,
                       // pointer converts to demo_str via the constructor
```

Mark it `explicit` and the implicit conversion is no longer allowed:

```cpp
class demo_str {
public:
    explicit demo_str(const char* str);
    // ...
};

f("McCoy");                  // error: copy-initialization cannot
                             // use an explicit constructor
f(demo_str("McCoy"));        // OK: direct-initialization
```

Direct-initialization may invoke an `explicit` constructor; copy-initialization may not.

## Default-initialization

No initializer at all:

```cpp
demo_str ds;   // default constructor called
int x;         // left uninitialized
```

- Class type with a default constructor: it is called.
- Scalar: left uninitialized, as in C.
- Terminology: the standard calls the do-nothing case vacuous initialization. The lifetime still begins; "uninitialized" describes the value, "default-initialized" describes the initialization performed.

## The most vexing parse

Empty parentheses do not declare a default-constructed object:

```cpp
demo_str ds();   // declares a function: no arguments, returns demo_str
```

Anything that can be read as a declaration is read as one. Classic form:

```cpp
std::vector<int> v1(std::istream_iterator<int>(std::cin),
                    std::istream_iterator<int>());
```

Intended: construct `v1` from two iterators. Parsed as: declaration of a function `v1` taking an `istream_iterator<int>` parameter named `cin` and an unnamed `istream_iterator<int>` parameter; the extra parentheses are ignored as superfluous.

## Value-initialization

Empty parentheses do mean something where they are allowed as an initializer — member initializer list, `new` expression, right-hand side:

```cpp
auto p = new int();   // value-initialized: 0
```

What value-initialization does depends on `T`:

- Class type with a user-provided default constructor: call it.
- Array: value-initialize every element.
- Scalar: zero-initialize.
- Otherwise (no user-provided constructors, typically an aggregate): zero-initialize the object, then default-initialize its members — members may be class types whose constructors must run.

Consequence: value-initializing a class recursively value-initializes members only when there is no user-provided default constructor. If a user-provided default constructor leaves a scalar member uninitialized, that member remains uninitialized:

```cpp
struct T {
    int x;
    T() {}        // user-provided; x not initialized
};

T t{};            // value-initialization calls T(); t.x indeterminate
```

With a compiler-generated default constructor, members are value-initialized recursively.

### Value-initialization in C++03

Roundabout, because of the vexing parse:

```cpp
demo_str ds1;                // default-initialization
demo_str ds2();              // function declaration
demo_str ds3 = demo_str();   // value-initialization + copy-initialization
```

- The third form looks like default-initialization done in another language's style; removing the initializer often means the same thing, but not always.
- Before C++17 it required an accessible copy constructor. A type with copy operations disabled in the C++03 style could not be value-initialized this way. Since C++17, mandated copy elision removes that requirement.

## Problems in C++03 that modern C++ addressed

Three categories — scalars, aggregates, class types with constructors — and no form of initialization worked for all of them:

- Scalars and classes could not be brace-initialized.
- Aggregates could not be direct-initialized.

Consequences:

1. **No uniform initialization syntax.** In a template, the author had to guess which form would work for the unknown `T`.
2. **Narrowing conversions unguarded.** Initializing with a value that loses information was silently accepted: `float` to `int` discards the fraction, `int` to `short` may not fit, `int` to `float` can lose exactness because same-sized `float` cannot represent every `int` exactly.
3. **Value-initialization roundabout** and easily misread, as above.
4. **Container contents hard to specify.** Arrays could be initialized with arbitrary contents; a `vector` needed iterators over some other collection that already held the values.

All worse in templates:

```cpp
template <typename T>
void g(T x) {
    T y = x;   // narrowing? depends on T
    T z;       // uninitialized, or default constructor ran? depends on T
    // value-initialization required copy-constructibility;
    // brace-initialization required an aggregate
}
```

## Uniform initialization syntax: braces

Modern C++ allows brace-initialization for all types — scalars, aggregates, classes with constructors:

```cpp
int x{5};
widget w{1000, 6.5};
demo_str ds{"Hello", 5};
```

Intended as the one true way to initialize; in practice other forms still have good reasons to exist.

### Empty braces: value-initialization without the parse problem

```cpp
int y();    // function declaration
int z{};    // object, zero-initialized

demo_str ds{};        // value-initialization: default constructor
auto p = new int{};   // value-initialization in a new expression
```

In a template this is the reliable "initialized to something" form:

```cpp
template <typename T>
void g() {
    T obj{};   // class type: default constructor;
               // scalar: zero-initialized
}
```

Caveat from value-initialization above: if `T` has a user-provided default constructor that leaves a scalar member uninitialized, that member is still uninitialized. With a generated default constructor, members are value-initialized recursively.

## Direct-list-initialization

Braces performing direct-initialization:

```cpp
demo_str ds1{"Hello", 5};
int y{x};
```

- Usable in the same places as direct-initialization, including member initializer lists.
- With the `demo_str` definition so far, parentheses and braces invoke the same constructors. Differences appear with narrowing and `initializer_list` constructors, below.

## Copy-list-initialization

`=` with braces on the right:

```cpp
demo_str ds2 = {"Hello", 5};
int y = {5};
```

- Similar to copy-initialization, with the same key difference from the direct form: `explicit` constructors are not considered.

```cpp
class demo_str {
public:
    explicit demo_str(const char* str);
    // ...
};

demo_str c1{"Crusher"};    // OK: direct-list-initialization
demo_str c2 = {"Crusher"}; // error: copy-list-initialization
                           // requires an implicit conversion
```

## Brace-initialization prohibits narrowing conversions

```cpp
int a = 12.3;    // OK: truncates to 12
int b{12.3};     // error: narrowing conversion

char c{i};       // error if i is a non-constant int
float f{i};      // error: int to float may lose exactness
```

- Exception: constant expressions the compiler can check. If the value provably fits, or is exactly representable, the conversion is allowed:

```cpp
char c{12};      // OK: 12 fits in char
float f{12};     // OK: 12 exactly representable as float
```

- For a non-constant initializer the compiler must assume narrowing and reject it.
- When narrowing is genuinely wanted, mark it explicitly rather than letting it happen silently:

```cpp
int b{static_cast<int>(12.3)};
```

- Assignment has no brace form, so narrowing on assignment is still allowed silently; an explicit cast conveys intent there too:

```cpp
b = static_cast<int>(12.3);
```

## `initializer_list` constructors

A constructor taking `std::initializer_list<T>` lets a type be constructed from a list of values — the fix for container contents:

```cpp
class demo_str {
public:
    demo_str(std::initializer_list<char> list);
    // ...
};

demo_str a{'H', 'e', 'l', 'l', 'o'};    // direct-list-initialization
demo_str b = {'H', 'e', 'l', 'l', 'o'}; // copy-list-initialization
```

- `initializer_list` is a lightweight view (pointer + size), so it is typically passed by value; copying it is shallow and cheap. The elements themselves are `const`.
- Nothing magical ties it to braces. An `initializer_list` object can be created explicitly and passed to other forms of initialization; braces are the convenient spelling, not a requirement.
- Empty braces with both a default constructor and an `initializer_list` constructor: the default constructor is chosen. With only an `initializer_list` constructor, empty braces mean an empty list. Avoid writing types where an empty list and default construction mean different things.

Possible implementation:

```cpp
demo_str::demo_str(std::initializer_list<char> list)
    : stored_length(list.size()),
      actual_str(new char[list.size() + 1])
{
    std::copy(list.begin(), list.end(), actual_str);
    actual_str[stored_length] = '\0';
}
```

`initializer_list` supports `begin()`/`end()`/`size()`, so it can be treated much like a container for reading.

### The confusion: `initializer_list` constructors are preferred

For a class template such as `vector` (simplified):

```cpp
template <typename T>
class vector {
public:
    vector();
    explicit vector(std::size_t count);
    vector(std::size_t count, const T& value);
    vector(std::initializer_list<T> init);
    // ...
};
```

```cpp
std::vector<int> a;          // default constructor
std::vector<int> b(12);      // count constructor: 12 elements
std::vector<int> c(12, -1);  // count + value: 12 copies of -1
std::vector<int> d{12, -1};  // initializer_list: elements 12 and -1
```

Overload resolution for list-initialization strongly prefers an `initializer_list` constructor whenever the brace elements can all be converted to the list's element type — even when another constructor also matches. `vector`'s count parameter is unsigned and `int` converts to it, so both readings are viable; braces choose the list.

This is the main reason parentheses versus braces can invoke different constructors, and why `T t1(1, 2, 3);` and `T t2{4, 5, 6};` from the opening may differ.

The preference only bites when all brace elements can be read as the same element type:

```cpp
demo_str ds{"Hello", 5};   // constructor (const char*, int):
                           // "Hello" and 5 cannot both be char,
                           // so no initializer_list<char> reading
```

### Designing with `initializer_list` constructors

- Decide up front whether a type should have one. The standard library types are a reasonable model.
- Do not add or remove an `initializer_list` constructor from an existing type: it can silently change the meaning of existing brace-initialization code.

```cpp
class C {
public:
    C(int, int);                    // constructor 2
    // later added:
    C(std::initializer_list<int>);  // constructor 3
};

C c1{10, 20};   // called constructor 2 before;
                // silently calls constructor 3 after
```

Removing one has the symmetric problem. The standard library was in a special position in C++11: no brace-initialization code for `vector` existed yet, so no meaning could silently change. Ordinary types change more often and are maintained less rigorously, so the risk is real.

## Initialization in templates: follow the standard library

Brace-initialization was meant to be the uniform syntax, but the `initializer_list` preference makes it the wrong default inside templates and forwarding functions:

```cpp
auto p = std::make_unique<std::vector<int>>(12, -1);
// 12 copies of -1, or elements {12, -1}?
```

It depends on how `make_unique` is written. Simplified:

```cpp
// direct-initialization: vector(12, -1) -> 12 copies of -1
return std::unique_ptr<T>(new T(std::forward<Args>(args)...));

// direct-list-initialization: vector{12, -1} -> elements 12, -1
return std::unique_ptr<T>(new T{std::forward<Args>(args)...});
```

Standard library rule: `make_unique` and similar functions use direct-initialization (parentheses), so the first reading applies. Reason: a caller who wants the `initializer_list` constructor can pass an explicit `initializer_list` argument; the reverse is not possible.

```cpp
auto p = std::make_unique<std::vector<int>>(
    std::initializer_list<int>{12, -1});   // elements 12 and -1
```

Guideline: follow the standard library model in templates. If there is a good reason to differ, document it clearly in the interface.

## Aggregate direct-initialization with parentheses (C++20)

Originally `make_unique` could not initialize an aggregate, because aggregates only supported brace-initialization. C++20 allows parenthesized initialization of aggregates:

```cpp
struct widget {
    int id;
    double price;
};

widget w(1000, 6.5);   // C++20: aggregate initialization with ()
auto p = std::make_unique<widget>(1000, 6.5);   // now works
```

This removes the remaining gap in using direct-initialization uniformly in templates.

## Takeaways

- The initialization rules evolved the way they did to avoid breaking existing code; the forms are historical layers, not a clean design.
- Name the form precisely — direct, copy, default, value, direct-list, copy-list, aggregate — and separately which constructor runs. The two are not the same question.
- Braces give value-initialization without the vexing parse, and protection against narrowing.
- Parentheses and braces can select different constructors when an `initializer_list` constructor exists; braces prefer it.
- Decide up front whether a type has an `initializer_list` constructor; adding or removing one later can silently change existing code.
- In templates, initialize with parentheses, as the standard library does, unless there is a documented reason not to.

## Still to cover

- Designated initializers (C++20).
- Reference initialization and lifetime extension.
- Static/thread-local initialization order and the static initialization order fiasco.
- In-class member initializers and their interaction with member initializer lists.
