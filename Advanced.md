# Advanced Features

This page covers advanced features and customization options available in Lane2Lane.

## Conditional Execution

Control whether lanes should run based on conditions:

```python
class Conditional(Lane):
    @classmethod
    def condition(cls, name: str):
        # Only run this lane if the name contains "SPECIAL"
        return "SPECIAL" in name
```

This is useful for:

- Creating specialized lanes that only run in certain contexts
- Implementing feature flags in your pipeline
- Building conditional processing branches

## Custom Naming

Provide custom names or aliases for lanes:

```python
class CustomNamed(Lane):
    @classmethod
    def name(cls) -> Iterable[str]:
        yield "MY_CUSTOM_LANE"
        yield "PROCESSOR"  # An alias
```

Custom names allow:

- More descriptive lane names
- Multiple ways to reference the same lane
- Organizing lanes by purpose or category

## Maximum Run Count

Limit how many times a lane can run:

```python
class OneTime(Lane):
    @classmethod
    def max_run_count(cls) -> int:
        return 1  # Run this lane only once
```

This is particularly useful for:

- Stateful lanes that should only run once
- Initialization lanes that should only execute on startup
- Performance optimization for expensive operations

## Hidden Lanes

Make lanes invisible to certain operations:

```python
class Hidden(Lane):
    @classmethod
    def hidden(cls) -> bool:
        return True  # This lane will be hidden
```

Hidden lanes are useful for:

- Internal implementation details
- Helper lanes that shouldn't be directly called
- Temporary or debugging lanes

## Error Handling

Lane2Lane provides several ways to handle errors:

### 1. Terminate on Error

Control whether a lane terminates on error:

```python
class ContinueOnError(Lane):
    @classmethod
    def terminate_on_error(cls):
        return False  # Continue execution even if errors occur
```

### 2. Try-Except in Process

Handle errors within the process method:

```python
def process(self, value):
    try:
        # Risky operation
        result = process_data(value)
        yield result
    except Exception as e:
        # Handle the error
        self.errors.append(e)
        yield {"error": str(e)}
```

### 3. Error Tracking

Access errors that occurred during lane execution:

```python
# Access errors from the current lane
lane_errors = my_lane.errors

# Access all errors from all lanes
global_errors = Lane.global_errors()
```

## Performance Tracking

Monitor execution time and lane performance:

```python
# Check the duration of a lane
execution_time = my_lane.duration

# Log performance data
def process(self, value):
    start_time = time.time()
    result = transform(value)
    duration = time.time() - start_time
    print(f"Processed in {duration:.4f} seconds")
    yield result
```

## Lane Registration

Lane2Lane can automatically discover and register lane classes:

```python
# Register all Lane subclasses in the application
Lane.register_all()

# Register lanes in a specific module
Lane.register_module(my_module)
```

This enables:

- Automatic discovery of lanes
- Dynamic loading of pipeline components
- Plugin-based architecture

## Stateful Lanes

Maintain state across multiple processed items:

```python
class Stateful(Lane):
    # Class variable for state shared across all instances
    counter = 0

    def __init__(self, primary_lane=None):
        super().__init__(primary_lane)
        # Instance variable for state specific to this instance
        self.processed_items = []

    def process(self, value):
        # Update state
        self.__class__.counter += 1
        self.processed_items.append(value)

        # Use state in processing
        value["count"] = self.__class__.counter
        value["history"] = len(self.processed_items)

        yield value
```

## Customizing Lane Initialization

Override the `init` method to customize lane initialization:

```python
class CustomInit(Lane):
    def init(self):
        # Custom initialization logic
        self.cache = {}
        self.api_client = APIClient()
        self.logger = setup_logger(self.__class__.__name__)
```

## Advanced Lane Chaining

Create complex pipeline structures with branching and rejoining:

```python
class Branching(PrimaryLane):
    lanes = {
        -10: ValidationLane,
        0: None,  # This lane itself doesn't process
    }

    def process(self, value):
        if value["type"] == "user":
            # Start the user processing branch
            user_results = Lane.start("USER_PROCESSING")
            yield from user_results
        elif value["type"] == "order":
            # Start the order processing branch
            order_results = Lane.start("ORDER_PROCESSING")
            yield from order_results
        else:
            # Default processing
            yield value
```

## Dynamic Lane Configuration

Configure lanes dynamically at runtime:

```python
def configure_pipeline(config_options):
    class Dynamic(PrimaryLane):
        # Build lanes dictionary dynamically
        lanes = {}

        @classmethod
        def setup(cls):
            # Clear existing configuration
            cls.lanes.clear()

            # Add lanes based on configuration
            priority = -100
            for option, enabled in config_options.items():
                if enabled:
                    # Add the lane if enabled
                    lane_class = AVAILABLE_LANES.get(option)
                    if lane_class:
                        cls.lanes[priority] = lane_class
                        priority += 10

    # Configure the pipeline
    Dynamic.setup()

    # Run the pipeline
    return Lane.start("DYNAMIC")
```

These advanced features allow for sophisticated pipeline configurations, error handling, and customizations to meet complex requirements.
