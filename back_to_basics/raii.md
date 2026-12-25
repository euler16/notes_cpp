# RAII

Source: [Back to Basics: RAII in C++ - Andre Kostur - CppCon 2022](https://www.youtube.com/watch?v=Rfu06XAhx90)

Slides: [Cppcon 2022 - Back to Basics - RAII](https://github.com/CppCon/CppCon2022/blob/main/Presentations/Cppcon-2022-Back-to-Basics-RAII.pdf)

## Resource

- A resource is acquired by one operation and released by another.
- Memory is only one example.

| Resource | Acquire | Dispose |
| --- | --- | --- |
| Memory | `p = new T` | `delete p` |
| C file | `fp = std::fopen(name, mode)` | `std::fclose(fp)` |
| Joinable thread | create thread | join thread |
| Mutex lock | `mutex.lock()` | `mutex.unlock()` |

## Problems with manual disposal

- Leak: resource is never disposed.
- Use after disposal: resource is used after `delete`, `fclose`, unlock, etc.
- Double disposal: disposal operation runs twice.

Manual mutex handling breaks as exit paths are added:

```cpp
bool fn(std::mutex& someMutex, SomeDataSource& src) {
    someMutex.lock();

    BufferClass buffer;
    if (!src.readIntoBuffer(buffer)) {
        someMutex.unlock();  // early return
        return false;
    }

    buffer.display();        // may throw
    someMutex.unlock();
    return true;
}
```

- Every return needs an unlock.
- Every exception path needs an unlock.
- Adding `try` / `catch` only for cleanup makes the function harder to read.

## RAII

Resource Acquisition Is Initialization.

- Acquire the resource in the constructor, or take ownership of it there.
- Dispose of the resource in the destructor.
- The RAII object owns the resource.
- Resource lifetime is tied to object lifetime.

```cpp
bool fn(std::mutex& someMutex, SomeDataSource& src) {
    std::lock_guard lock{someMutex};

    BufferClass buffer;
    if (!src.readIntoBuffer(buffer)) {
        return false;        // lock_guard unlocks here
    }

    buffer.display();        // lock_guard also unlocks if this throws
    return true;
}
```

- Normal return: destructor runs.
- Early return: destructor runs.
- Exception: stack unwinding runs destructors of fully constructed local objects.
- Local object does not go out of scope twice, so disposal is not repeated by scope exit.

RAII is not limited to automatic storage duration.

- Member object: resource is released when the containing object is destroyed.
- Heap object: resource is released when the owning object is destroyed.
- Static object: resource is released during static destruction.
- Moving an RAII object can transfer ownership, e.g. moving a `std::jthread` into a container.

Static RAII objects need care:

- Construction order across translation units is not specified.
- Destruction happens in reverse construction order.
- Dependencies between static resources can still cause static initialization order problems.

## Standard RAII classes

| Class | Resource |
| --- | --- |
| `std::lock_guard` | One mutex lock for a scope |
| `std::unique_lock` | Mutex lock that can be unlocked and relocked |
| `std::scoped_lock` | One or more mutex locks for a scope |
| `std::unique_ptr` | Sole ownership of a pointer |
| `std::shared_ptr` | Reference-counted shared ownership |
| `std::jthread` | Joinable thread; joins on destruction |
| `std::fstream` | Open file; closes on destruction |

## Access to the underlying resource

- `.get()` / `.native_handle()` exposes the raw resource without transferring ownership.
- Treat `.get()` as a warning sign in review.
  - Is the raw handle being stored somewhere?
  - Can it outlive the RAII object?
  - Can another owner dispose of it?
- `.release()` gives up ownership and returns the raw resource.
  - Caller becomes responsible for disposal.
  - Mark a custom `release()` as `[[nodiscard]]`.
  - Calling `release()` and ignoring the result leaks the resource.

## Limits

RAII does not solve everything.

- Resource cycles: e.g. `shared_ptr` objects owning each other.
- Deadlocks: locking order still matters.
- Raw pointers copied from `.get()` can still dangle.
- Disposal can fail, but a destructor has no good way to report the failure.
  - Throwing from a destructor is dangerous, especially during stack unwinding.
  - `std::fclose` returns a value; ignoring it also ignores close errors.

## Pointer resource: use `unique_ptr` first

If the resource is already represented as a pointer, `std::unique_ptr` can usually manage it.

- First template parameter: pointer type.
- Second template parameter: deleter / disposal operation.
- Disposal does not have to be `delete`.

Example: `FILE*` needs `std::fclose`, not `delete`.

```cpp
struct file_closer {
    void operator()(std::FILE* stream) const {
        std::fclose(stream);
    }
};

using cfile = std::unique_ptr<std::FILE, file_closer>;
```

C++20 version:

```cpp
using cfile = std::unique_ptr<
    std::FILE,
    decltype([](std::FILE* fp) { std::fclose(fp); })>;
```

Factory function hides `fopen` / `fclose` from callers:

```cpp
auto make_cfile(char const* filename, char const* mode) {
    std::FILE* stream = std::fopen(filename, mode);
    if (!stream) {
        throw std::runtime_error{"Failed to open file"};
    }
    return cfile{stream};
}

void fn() {
    auto file = make_cfile("filename.txt", "w");
    std::fprintf(file.get(), "Data for the file");
}   // fclose called here
```

- Throwing on failed `fopen` means `cfile` always holds a valid `FILE*` in this design.
- Caller should use `make_cfile`, not call `fopen` and `fclose` directly.
- `shared_ptr` also supports custom disposal when shared ownership is needed.

## Writing an RAII class

Questions to answer before writing the class:

### Default acquisition

- Is there a resource the default constructor should acquire?
- Example: initialise a library in the constructor, shut it down in the destructor.
- Default acquisition does not rule out an empty state.

### Empty state

- Is there a valid empty state, like `nullptr` in `unique_ptr`?
- Destructor must handle empty state.
- Destructor must also handle early release.

### Adopting a resource

- Can the class take ownership of a resource acquired elsewhere?
- If yes, provide a constructor for it.
- Single-parameter adopting constructor should usually be `explicit`.

### Copyable?

- What would copying mean?
- Two owners of the same resource can cause double disposal.
- `unique_ptr`: not copyable.
- `shared_ptr`: copyable, because ownership is shared and reference-counted.
- If copying is wrong, delete copy constructor and copy assignment.

### Movable?

- Should ownership move to another object or into a container?
- `unique_ptr` and `shared_ptr`: movable.
- `scoped_lock`: neither copyable nor movable; it is tied to a scope.
- If moving is wrong, delete move constructor and move assignment.

Rule of Five applies:

- Destructor
- Copy constructor
- Copy assignment
- Move constructor
- Move assignment

If the destructor does something special, decide what the other four do.

### Access or hide the representation?

- Expose `.get()` / `.native_handle()` only if users need the raw resource.
- Hiding it means providing member functions for the operations users need.
- Hiding is safer, but users may need an operation the class did not anticipate.

### Dependent resources

- If one resource creates another, return an RAII object for the dependent resource.
- Example: database object returns a transaction object.
- Do not return a naked transaction handle if it also needs disposal.

### Release

- Should users be able to take the resource back?
- If yes, provide `release()`.
- Mark it `[[nodiscard]]`.

## Example: `unique_unlock`

Reverse of a lock guard: unlock in constructor, lock again in destructor.

```cpp
template <class Mutex>
class unique_unlock {
public:
    explicit unique_unlock(std::unique_lock<Mutex>& p_lock)
        : lock{p_lock} {
        lock.unlock();
    }

    unique_unlock(unique_unlock const&) = delete;
    unique_unlock& operator=(unique_unlock const&) = delete;
    unique_unlock(unique_unlock&&) = delete;
    unique_unlock& operator=(unique_unlock&&) = delete;

    ~unique_unlock() {
        lock.lock();
    }

private:
    std::unique_lock<Mutex>& lock;
};
```

Usage:

```cpp
std::mutex mut;

void fn() {
    std::unique_lock ul{mut};
    // work protected by mutex

    {
        unique_unlock unl{ul};
        // work not protected by mutex
    }   // mutex locked again here

    // more work protected by mutex
    // shared state may have changed while unlocked
}
```

- Destructor blocks until the mutex is acquired again.
- State protected by the mutex may have changed during the unlocked section.

## Scope

RAII makes scope part of resource management.

- ES.5: Keep scopes small.
- ES.20: Always initialize an object.
- ES.21: Do not introduce a variable before it is needed.
- ES.22: Do not declare a variable until there is a value to initialize it with.

For a mutex:

- Do not lock earlier than needed.
- Do not keep the lock longer than needed.
- Put the `lock_guard` close to the protected work.

## To implement

- `lock_guard`
- `unique_ptr`
- `shared_ptr`
