# Lvalue and rvalue

Sources: [Value categories - cppreference.com](https://cppreference.com/cpp/language/value_category), [Reference declaration - cppreference.net](http://cppreference.net/cpp/language/reference.html)

## Lvalue

- Expression that refers to an identifiable object.
- Object continues to exist after the expression.

```cpp
int x = 10;
int* p = &x;
std::vector<int> v{1, 2, 3};

x;     // lvalue
*p;    // lvalue
v[0];  // lvalue
```

- Lvalue is not always assignable.

```cpp
const int x = 10;
x;        // lvalue
// x = 20;  // invalid: x is const
```

## Rvalue

- Expression that produces a temporary value.
- Temporary is usually about to disappear.

```cpp
42;
x + 1;
std::string{"hello"};
make_widget();  // if it returns Widget by value
```

Names come from assignment:

```cpp
x = 10;     // x identifies an object
// 10 = x;  // invalid: 10 does not identify an object
```

Real distinction: identity and lifetime.

- Lvalue: existing object. Do not steal from it unless explicitly allowed.
- Rvalue: temporary value. Its contents may be taken because it is going away.

## Address of an rvalue

Built-in `&` cannot be applied directly to an rvalue.

```cpp
int x = 10;

&x;        // valid
&(x + 1);  // invalid
&42;       // invalid
```

Temporary object can still exist in memory and have an address. Need an lvalue expression to refer to it.

Bind temporary to a reference:

```cpp
const int& r = 42;
&r;  // valid: r is an lvalue
```

Ask temporary for `this`:

```cpp
struct Widget {
    Widget* address() { return this; }
};

Widget{}.address();  // valid during the expression
```

Pointer dangles after the full expression:

```cpp
Widget* p = Widget{}.address();
// temporary Widget has been destroyed
```

Subobject through an lvalue expression:

```cpp
auto* p = &std::array<int, 3>{1, 2, 3}[0];
// p dangles after the statement: temporary array is destroyed
```

Class can overload `operator&`:

```cpp
struct Evil {
    Evil* operator&() && { return this; }
};

&Evil{};  // calls Evil::operator&, not built-in &
```

- `std::addressof` bypasses overloaded `operator&`.
- `std::addressof` still takes an lvalue reference.

## `const int& x = 10`

Read as: `x` is a reference to a `const int`, initialized with `10`.

Reference normally aliases an existing object:

```cpp
int y = 10;
const int& x = y;

y = 20;
x;  // 20
```

With a literal, there is no named object first:

```cpp
const int& x = 10;
```

- Compiler creates a hidden temporary `int` containing `10`.
- `x` refers to that temporary.
- Lifetime extension: temporary lives until `x` goes out of scope.
- Cannot modify through `x`.

```cpp
x;    // 10
&x;   // address of hidden temporary
// x = 20;  // invalid
```

Mental model:

```cpp
const int hidden = 10;
const int& x = hidden;
```

Not a literal source rewrite.

## `int& x = 10`

Invalid.

```cpp
const int& a = 10;  // allowed
int& b = 10;        // not allowed
int&& c = 10;       // allowed
```

- `int&`: existing modifiable object only.
- `const int&`: existing object or temporary, read-only.
- `int&&`: temporary or explicitly moved-from object.

```cpp
int x = 10;
int& b = x;  // allowed
```

## Local `const&` to a temporary

This is allowed:

```cpp
const Widget& widget = make_widget();
widget.inspect();
```

But normal value object is usually clearer:

```cpp
const Widget widget = make_widget();
widget.inspect();
```

- `widget` plainly owns the object.
- No extra copy in the normal case: copy elision, or move if elision does not apply.
- `const int& x = 10;` is mainly a teaching example. Prefer `const int x = 10;`.

Local `const&` to a temporary is useful in narrower cases.

Base reference to derived temporary:

```cpp
const Base& object = Derived{};
object.virtual_function();
```

Value object would slice:

```cpp
Base object = Derived{};  // only Base part remains
```

## Lvalue reference

`T&` binds to an existing object.

```cpp
Widget w;
Widget& ref = w;

ref.modify();  // modifies w
```

Cannot bind directly to a temporary:

```cpp
// Widget& ref = Widget{};  // invalid
```

Function parameter:

```cpp
void modify(Widget& widget);
```

Meaning: give me an existing object. I may modify it.

## Const lvalue reference

`const T&` binds to existing objects and temporaries.

```cpp
Widget w;

const Widget& a = w;
const Widget& b = Widget{};
```

Function parameter:

```cpp
void inspect(const Widget& widget);
```

Meaning: give me an object to read. I will not modify it or copy it.

Useful for parameters:

```cpp
void print(const std::string& text);

std::string s = "hello";
print(s);        // existing object
print("hello");  // temporary std::string
```

Qualification:

- Small type like `int`: pass by value usually preferable.
- Larger read-only object: `const T&` usually preferable.
- Function needs to keep its own copy: pass by value and move may be better.

## Rvalue reference

`T&&` binds to a temporary or explicitly moved-from object.

```cpp
Widget&& a = Widget{};

Widget w;
// Widget&& b = w;             // invalid: w is an lvalue
Widget&& b = std::move(w);     // valid
```

Function parameter:

```cpp
void consume(Widget&& widget);
```

Meaning: object is temporary, or caller no longer needs its contents. I may take its resources.

Basis of copy and move constructors:

```cpp
class Widget {
public:
    Widget(const Widget& other);  // copy constructor
    Widget(Widget&& other);       // move constructor
};
```

- Copy constructor: source must be left intact.
- Move constructor: source may be emptied.
- Example: moving `std::string` can steal its character buffer.

Rvalue reference does not itself own or move anything.

- It is a permission and overload-selection mechanism.
- Move constructor or move assignment does the actual moving.
- `std::move` does not move. It casts an expression to an rvalue.

## Parameter passing

Parameter is initialized from the argument. Same binding rules apply.

```cpp
void f(int& x);
void g(const int& x);
void h(int&& x);

int value = 10;

f(value);            // allowed
// f(10);            // not allowed

g(value);            // allowed
g(10);               // allowed

// h(value);         // not allowed
h(10);               // allowed
h(std::move(value)); // allowed
```

## Named rvalue reference

Named rvalue reference is an lvalue when its name is used.

```cpp
void consume(Widget&& widget) {
    Widget copy = widget;             // copies
    Widget moved = std::move(widget); // moves
}
```

- Inside `consume`, `widget` names an existing object.
- It continues to exist until the function returns.
- Write `std::move(widget)` to give permission to steal from it again.

## Returning a reference to a local

Experiment in Compiler Explorer:

```cpp
int& square(int num = 10) {
    int val = num + 10;
    return val;
}

int main() {
    std::cout << square();
}
```

Compiler warning:

```text
warning: reference to local variable 'val' returned
```

- Warning, not an error by default.
- Program compiled and ran.
- Result: `SIGSEGV`, program returned `139`.
- `val` is destroyed when `square` returns.
- Returned reference dangles.
- Reading it in `main` is undefined behaviour.

Assembly showed the failure:

```asm
mov eax, 0
ret
```

`square` returned a null address as the supposed reference. `main` then tried to read from `[rax]`.

Make the warning an error:

```text
-Werror=return-local-addr
```

Fix: return by value.

```cpp
int square(int num = 10) {
    int val = num + 10;
    return val;
}
```

Prints `20`.

Compiler Explorer: **Add new... -> Execution Only** runs the program and shows output.

## Summary

| Expression | `T&` | `const T&` | `T&&` |
| --- | --- | --- | --- |
| Existing object `w` | Yes | Yes | No |
| Temporary `Widget{}` | No | Yes | Yes |
| `std::move(w)` | No | Yes | Yes |

- `T&`: existing object; I may modify it.
- `const T&`: existing object or temporary; I will only read it.
- `T&&`: temporary or explicitly surrendered object; I may take its contents.
