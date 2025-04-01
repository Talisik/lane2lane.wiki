# Lanes

This page covers the core concepts behind lanes in Lane2Lane, including regular lanes, primary lanes, subscribers, and lane ordering.

## Lane Basics

A Lane is a processing unit that can transform, validate, filter, or enrich data. Lanes are Python classes that inherit from the abstract `Lane` class and implement a `process` method.

```python
from l2l import Lane

class MyLane(Lane):
    def process(self, value):
        # Process the value
        processed_value = do_something(value)
        yield processed_value
```

The `process` method receives input data, processes it, and yields results. The use of `yield` allows lanes to produce multiple results or stream data.

## Lane Types

Lane2Lane has several specialized lane types:

### Regular Lanes

Process data and yield results. These are the most common lane type.

```python
class TransformationLane(Lane):
    def process(self, value):
        transformed = transform(value)
        yield transformed
```

### Primary Lanes

Primary lanes are entry points for execution. They serve as the starting point of a processing pipeline.

There are two ways to create a primary lane:

1. **Inherit from PrimaryLane**

```python
from l2l import PrimaryLane

class MyPrimary(PrimaryLane):
    def process(self, value):
        # Process the input value
        result = transform_data(value)
        yield result
```

2. **Override the primary() Method**

```python
from l2l import Lane

class MyPrimary(Lane):
    @classmethod
    def primary(cls) -> bool:
        return True  # This makes it a primary lane

    def process(self, value):
        # Process the input value
        result = transform_data(value)
        yield result
```

Primary lanes are started using the static methods of the `Lane` class:

```python
# Start a specific primary lane
result = Lane.start("MY_PRIMARY")

# Start all primary lanes that match a name pattern
results = Lane.start_all("MY_PRIMARY")
```

### Subscribers

Subscribers are specialized lanes that generate their own data rather than processing input from previous lanes.

```python
from l2l import Subscriber

class DataSource(Subscriber):
    def get_payloads(self):
        # Fetch data from some source
        data = fetch_data_from_source()
        for item in data:
            yield item
```

Instead of implementing `process()`, you only need to implement `get_payloads()` to define where your data comes from.

## Lane Ordering

Lane2Lane allows you to define explicit ordering and dependencies between lanes using priority numbers:

```python
class Main(Lane):
    lanes = {
        -20: "Preprocess",   # Runs first
        -10: ValidationLane,     # Runs second
        0: PostProcess,      # Runs third
        10: Cleanup,         # Runs fourth
    }
```

The ordering rules are:

- **Negative priorities**: Lanes that run before the current lane
  - More negative values run first (e.g., -20 runs before -10)
- **Positive priorities**: Lanes that run after the current lane
  - Higher positive values run first (e.g., 10 runs before 5)

## Lane Lifecycle

Lanes follow this lifecycle:

1. **Initialization**: The `__init__` method is called, and the lane is prepared for execution.
2. **Processing**: The `process` method is called with input data.
3. **Result Generation**: The `process` method yields results.
4. **Termination**: The lane completes execution or is explicitly terminated.

## Lane Configuration

Lanes can be configured with various options:

```python
class Configured(Lane):
    # Define lanes to run before and after this lane
    lanes = {
        -10: "Preprocess",  # Run Preprocess before this lane
        -5: ValidationLane,     # Run ValidationLane after Preprocess but before this lane
        0: PostProcess,     # Run PostProcess after this lane
        10: Cleanup,        # Run Cleanup after PostProcess
    }

    def process(self, value):
        # Process the value
        processed_value = transform_data(value)
        yield processed_value
```

## Key Methods

The `Lane` class provides several important methods:

### Core Methods

- **`process(value)`**: The main processing method (must be implemented)
- **`init()`**: Called during initialization (optional)
- **`terminate()`**: Explicitly stop lane execution

### Class Methods

- **`primary()`**: Determine if this lane is a primary lane (default: False)
- **`name()`**: Get the name(s) of the lane (default: uppercase class name)
- **`condition(name)`**: Determine if this lane should run (default: True)
- **`max_run_count()`**: Maximum number of times this lane can run (default: unlimited)
- **`hidden()`**: Determine if this lane is hidden (default: False)

### Static Methods

- **`start(name)`**: Start a lane by name
- **`start_all(name=None)`**: Start all matching lanes
- **`get_all_lanes()`**: Get all registered lanes
- **`register_all()`**: Register all Lane subclasses

## Lane References

When defining lanes, you can specify them in several ways:

- **Class Reference**: `lanes = {-10: ValidationLane}`
- **String Name**: `lanes = {-10: "validation_lane"}`
- **None to Remove**: `lanes = {-10: None}` (removes a lane at this priority)

## Inheritance

Lane ordering is inherited from parent classes:

```python
class Base(Lane):
    lanes = {
        -10: ValidationLane,
    }

class Derived(Base):
    lanes = {
        -20: Preprocess,  # Runs before ValidationLane
        0: PostProcess,   # Runs after ValidationLane
    }
```

The `Derived` will automatically include `ValidationLane` at priority -10.
