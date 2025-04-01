# Installation

Lane2Lane can be installed directly from GitHub using pip:

```bash
pip install git+https://github.com/Talisik/lane2lane.git
```

## Requirements

Lane2Lane requires:

- Python 3.8 or higher
- fun-things package (automatically installed as a dependency)
- simple-chalk package (automatically installed as a dependency)

## Manual Installation

If you prefer to install from source:

1. Clone the repository:

   ```bash
   git clone https://github.com/Talisik/lane2lane.git
   ```

2. Navigate to the project directory:

   ```bash
   cd lane2lane
   ```

3. Install the package:
   ```bash
   pip install -e .
   ```

## Verifying Installation

You can verify the installation by importing Lane2Lane in Python:

```python
from l2l import Lane, PrimaryLane, Subscriber

print("Lane2Lane is installed correctly!")
```

## Next Steps

Once Lane2Lane is installed, check out the [Core Concepts](core-concepts/Overview.md) to get started.
