Sure! These are some of the most useful features of Python's `dataclasses`. Let's go through them one by one.

---

# 1. What is `@dataclass`?

A dataclass automatically generates common methods like:

* `__init__()`
* `__repr__()`
* `__eq__()`

Instead of writing:

```python
class Elevator:
    def __init__(self, elevator_id, current_floor=0):
        self.elevator_id = elevator_id
        self.current_floor = current_floor
```

You simply write:

```python
from dataclasses import dataclass

@dataclass
class Elevator:
    elevator_id: int
    current_floor: int = 0
```

Python creates the constructor automatically.

---

# 2. What is `slots=True`?

Normally, every Python object stores its attributes in a dictionary (`__dict__`).

Example:

```python
from dataclasses import dataclass

@dataclass
class Person:
    name: str
```

```python
p = Person("Alice")

print(p.__dict__)
```

Output:

```python
{'name': 'Alice'}
```

Because attributes are stored in a dictionary, you can add new ones anytime:

```python
p.age = 25

print(p.__dict__)
```

Output

```python
{
    'name': 'Alice',
    'age': 25
}
```

---

## With `slots=True`

```python
@dataclass(slots=True)
class Person:
    name: str
```

Now:

```python
p = Person("Alice")
```

Trying this:

```python
p.age = 25
```

gives

```
AttributeError:
'Person' object has no attribute 'age'
```

because only declared attributes are allowed.

---

### Benefits

### 1. Less memory

Objects don't need a dictionary.

Good when creating thousands or millions of objects.

Example:

```python
@dataclass(slots=True)
class Elevator:
    id: int
```

If your building has 10,000 elevators (or many requests), this saves memory.

---

### 2. Faster attribute access

Accessing

```python
e.current_floor
```

is slightly faster.

---

### 3. Prevent accidental attributes

Suppose you make a typo:

```python
e.currnt_floor = 10
```

Without slots:

Python silently creates a new variable.

With slots:

```
AttributeError
```

This catches bugs early.

---

## When should you use `slots=True`?

Use it when:

* the class is mainly for storing data
* attributes won't change dynamically
* you want lower memory usage
* you want to prevent accidental new attributes

Don't use it if you intentionally add attributes at runtime.

---

# 3. What is `field()`?

`field()` lets you customize how a dataclass field behaves.

Simple field:

```python
@dataclass
class Person:
    name: str
```

Customized field:

```python
from dataclasses import field

@dataclass
class Person:
    name: str
    age: int = field(default=20)
```

---

## Why not just write `=`?

Sometimes you can.

Example:

```python
age: int = 20
```

is equivalent to

```python
age: int = field(default=20)
```

But `field()` supports many additional options.

---

# 4. `default`

```python
field(default=0)
```

Example

```python
@dataclass
class Elevator:
    current_floor: int = field(default=0)
```

Same as

```python
current_floor: int = 0
```

---

# 5. `default_factory`

One of the most important features.

Instead of

```python
stops: set[int] = set()   # ❌ Wrong
```

write

```python
stops: set[int] = field(default_factory=set)
```

Why?

Because mutable objects should not be shared.

Wrong:

```python
@dataclass
class A:
    items: list = []
```

Every object shares the same list.

Correct:

```python
@dataclass
class A:
    items: list = field(default_factory=list)
```

Each object gets a new list.

Example:

```python
a = A()
b = A()

a.items.append(1)

print(a.items)
print(b.items)
```

Output

```
[1]
[]
```

Each object has its own list.

---

Your code uses

```python
up_stops: set[int] = field(default_factory=set)
```

Every elevator gets its own set.

---

# 6. Other useful `field()` options

## `init`

Don't include in constructor.

```python
@dataclass
class Employee:
    name: str
    id: int = field(init=False)
```

Now

```python
Employee("Alice")
```

works.

You set `id` later.

---

## `repr`

Hide from printing.

```python
password: str = field(repr=False)
```

Then

```python
print(user)
```

shows

```
User(name='Bob')
```

instead of

```
User(name='Bob', password='123')
```

---

## `compare`

Ignore during equality.

```python
timestamp: int = field(compare=False)
```

Now

```python
a == b
```

ignores the timestamp.

---

## `hash`

Control whether the field is used in hashing.

Useful when instances are used as dictionary keys or in sets.

---

## `metadata`

Store custom information.

```python
name: str = field(metadata={"max_length": 50})
```

Libraries can read this metadata.

---

## `kw_only` (Python 3.10+)

Makes the field keyword-only.

```python
@dataclass
class User:
    name: str
    age: int = field(kw_only=True)
```

Now

```python
User("Alice", age=20)
```

works, but

```python
User("Alice", 20)
```

raises an error.

---

# 7. Type hints used in dataclasses

Python supports many type hints that work well with dataclasses.

### Basic types

```python
name: str
age: int
price: float
is_active: bool
data: bytes
```

---

### Collections

```python
numbers: list[int]
names: list[str]

scores: dict[str, int]

visited: set[int]

pair: tuple[int, int]
```

---

### Optional values

```python
destination_floor: int | None
```

Equivalent to

```python
from typing import Optional

destination_floor: Optional[int]
```

---

### Union types

```python
value: int | str
```

Can be either an `int` or a `str`.

---

### Literal values

```python
from typing import Literal

direction: Literal["UP", "DOWN"]
```

Only those exact strings are valid.

---

### Any

```python
from typing import Any

data: Any
```

Can be any type.

---

### Custom classes

```python
class Elevator:
    ...

elevator: Elevator
```

---

### Nested collections

```python
floors: list[list[int]]

mapping: dict[str, list[int]]

requests: list[Request]

elevators: list[Elevator]
```

---

# 8. Your `Elevator` class explained

```python
@dataclass(slots=True)
class Elevator:
    elevator_id: int
    current_floor: int = 0
    direction: Direction = Direction.IDLE
    status: ElevatorStatus = ElevatorStatus.IDLE

    up_stops: set[int] = field(default_factory=set)
    down_stops: set[int] = field(default_factory=set)
```

* `slots=True`: saves memory, speeds up attribute access slightly, and prevents adding undeclared attributes.
* `current_floor = 0`: simple immutable default value.
* `direction = Direction.IDLE`: default enum value.
* `field(default_factory=set)`: creates a fresh empty `set` for each `Elevator` instance, avoiding shared mutable state.

For data-centric classes like `Request`, `Elevator`, and `Building`, using `@dataclass(slots=True)` with `field(default_factory=...)` for mutable fields is considered a good, idiomatic Python practice.
