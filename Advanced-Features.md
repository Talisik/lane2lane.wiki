# Advanced Features

Lane2Lane provides several advanced features that allow for sophisticated pipeline configurations, error handling, and optimizations.

## Key Advanced Features

1. **[Conditional Execution](Conditional-Execution)**: Control whether lanes should run based on conditions.

2. **[Custom Naming](Custom-Naming)**: Provide custom names and aliases for lanes.

3. **[Error Handling](Error-Handling)**: Configure how errors are handled and propagated through the pipeline.

4. **[Performance Tracking](Performance-Tracking)**: Monitor execution time and performance of lanes.

## Other Advanced Features

### Maximum Run Count

Limit how many times a lane can run:

```python
class OneTimeLane(Lane):
    @classmethod
    def max_run_count(cls) -> int:
        return 1  # Run this lane only once
```

### Hidden Lanes

Make lanes invisible to certain operations:

```python
class HiddenLane(Lane):
    @classmethod
    def hidden(cls) -> bool:
        return True  # This lane will be hidden
```

### Dynamic Lane Registration

Register lanes dynamically based on code structure:

```python
# Automatically find and register all Lane subclasses
Lane.register_all()

# Register lanes in a specific module
Lane.register_module(my_module)
```

## Next Steps

- Explore [Conditional Execution](Conditional-Execution) for dynamic pipeline behavior
- Learn about [Custom Naming](Custom-Naming) for flexible lane identification
- Understand [Error Handling](Error-Handling) for robust pipelines
- Check out [Performance Tracking](Performance-Tracking) for monitoring and optimization
