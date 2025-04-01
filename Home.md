# Lane2Lane

Lane2Lane is a Python library for creating flexible, chainable, and prioritized processing pipelines. It allows you to define sequential processing steps (lanes) that can be executed in a specific order with dependency relationships.

## Navigation

- [Lanes](Lanes.md) - Core concepts and implementation details
- [Examples](Examples.md) - Practical examples of using Lane2Lane
- [Advanced](Advanced.md) - Advanced features and customization options

## Installation

```bash
# Install directly from GitHub
pip install git+https://github.com/Talisik/lane2lane.git
```

## Requirements

- Python 3.8+
- fun-things
- simple-chalk

## Quick Start

```python
from l2l import Lane, PrimaryLane

# Define a simple processing lane
class ProcessingLane(Lane):
    def process(self, value):
        processed_value = f"{value} - processed"
        yield processed_value

# Define a primary lane that uses the processing lane
class Main(PrimaryLane):
    lanes = {
        -10: ProcessingLane,  # Run ProcessingLane before this lane
    }

    def process(self, value):
        result = f"{value} - main"
        yield result

# Run the pipeline
results = Lane.start("MAIN")

# Process the results
for result in results:
    print(result)
```
