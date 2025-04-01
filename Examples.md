# Examples

This page provides practical examples of using Lane2Lane for various use cases.

## Basic Example

Here's a basic example to get started with Lane2Lane:

```python
from l2l import Lane, PrimaryLane

# Define a simple processing lane
class ProcessingLane(Lane):
    def process(self, value):
        print(f"Processing: {value}")
        processed = f"{value} - processed"
        yield processed

# Define a formatting lane
class FormattingLane(Lane):
    def process(self, value):
        print(f"Formatting: {value}")
        formatted = f"[{value}]"
        yield formatted

# Define a primary lane that combines the others
class Main(PrimaryLane):
    lanes = {
        -10: ProcessingLane,  # Run ProcessingLane before this lane
        0: FormattingLane,    # Run FormattingLane after this lane
    }

    def process(self, value):
        print(f"Main: {value}")
        result = f"{value} - main"
        yield result

# Run the pipeline
results = Lane.start("MAIN")

# Print the results
for result in results:
    print(f"Result: {result}")
```

Output:

```
Processing: Hello World
Main: Hello World - processed
Formatting: Hello World - processed - main
Result: [Hello World - processed - main]
```

## Direct Lane Execution with run()

Sometimes you might want to run a lane directly without starting a full pipeline. The `run()` method allows you to execute a lane instance directly with a specific input:

```python
from l2l import Lane

# Define a simple processing lane
class ProcessingLane(Lane):
    def process(self, value):
        processed_value = f"{value} - processed"
        yield processed_value

# Create an instance of the lane
lane = ProcessingLane()

# Run the lane directly with an input value
results = lane.run("Hello World")

# Process the results
for result in results:
    print(f"Result: {result}")
```

Output:

```
Result: Hello World - processed
```

### Chaining Lane Executions Manually

You can also chain multiple lanes manually by passing the output of one lane as input to another:

```python
from l2l import Lane

# Define multiple processing lanes
class UppercaseLane(Lane):
    def process(self, value):
        yield value.upper()

class AddPrefixLane(Lane):
    def process(self, value):
        yield f"PREFIX: {value}"

class AddSuffixLane(Lane):
    def process(self, value):
        yield f"{value} (processed)"

# Create instances of each lane
uppercase_lane = UppercaseLane()
prefix_lane = AddPrefixLane()
suffix_lane = AddSuffixLane()

# Chain the lanes manually
input_value = "hello world"
uppercase_results = list(uppercase_lane.run(input_value))
prefix_results = list(prefix_lane.run(uppercase_results[0]))
suffix_results = list(suffix_lane.run(prefix_results[0]))

# Get the final result
final_result = suffix_results[0]
print(f"Final result: {final_result}")
```

Output:

```
Final result: PREFIX: HELLO WORLD (processed)
```

This approach gives you more control over the execution flow, allowing you to:

- Run lanes conditionally based on runtime logic
- Process intermediate results between lane executions
- Combine lanes in different ways based on dynamic requirements
- Debug individual lane behavior

## Student Data Processing Example

This example demonstrates a complete data processing pipeline using Lane2Lane to process student data, calculate grades, and format the results:

```python
from l2l import Lane, PrimaryLane, Subscriber

# Data source that fetches student records
class StudentDataSubscriber(Subscriber):
    def get_payloads(self):
        # In a real application, this might fetch from a database or API
        data = [
            {"id": 1, "name": "Alice", "score": 85},
            {"id": 2, "name": "Bob", "score": 92},
            {"id": 3, "name": "Charlie", "score": 78},
            {"id": 4, "name": "Diana", "score": 65},
            {"id": 5, "name": "Edward", "score": 95},
        ]
        for item in data:
            yield item

# Validation lane to ensure data format is correct
class ValidationLane(Lane):
    def process(self, value):
        if not isinstance(value, dict):
            raise ValueError(f"Expected dictionary, got {type(value)}")

        # Check required fields
        required_fields = ["id", "name", "score"]
        for field in required_fields:
            if field not in value:
                raise ValueError(f"Missing required field: {field}")

        # Validate score is a number between 0 and 100
        if not isinstance(value["score"], (int, float)):
            raise ValueError(f"Score must be a number, got {type(value['score'])}")

        if value["score"] < 0 or value["score"] > 100:
            raise ValueError(f"Score must be between 0 and 100, got {value['score']}")

        yield value

# Processing lane to calculate grades
class GradeCalculationLane(Lane):
    def process(self, value):
        # Add grade based on score
        score = value["score"]

        if score >= 90:
            value["grade"] = "A"
        elif score >= 80:
            value["grade"] = "B"
        elif score >= 70:
            value["grade"] = "C"
        elif score >= 60:
            value["grade"] = "D"
        else:
            value["grade"] = "F"

        # Add pass/fail status
        value["passed"] = score >= 60

        yield value

# Statistics lane to add relative performance
class StatisticsLane(Lane):
    # Maintain state across all processed items
    all_scores = []

    def process(self, value):
        # Add this score to our collected scores
        self.all_scores.append(value["score"])

        # Calculate percentile (simplified)
        below_count = sum(1 for s in self.all_scores if s < value["score"])
        percentile = (below_count / len(self.all_scores)) * 100
        value["percentile"] = round(percentile, 1)

        yield value

    @classmethod
    def max_run_count(cls) -> int:
        # Only one instance of this lane should run per pipeline
        return 1

# Output formatting lane
class FormattingLane(Lane):
    def process(self, value):
        # Format for human-readable output
        result = (
            f"Student: {value['name']} (ID: {value['id']})\n"
            f"Score: {value['score']}/100 (Grade: {value['grade']})\n"
            f"Percentile: {value['percentile']}%\n"
            f"Status: {'PASSED' if value['passed'] else 'FAILED'}\n"
        )
        yield result

# Main primary lane that orchestrates the pipeline
class StudentProcessing(PrimaryLane):
    lanes = {
        -50: StudentDataSubscriber,   # First fetch the data
        -40: ValidationLane,          # Then validate it
        -30: GradeCalculationLane,    # Calculate grades
        -20: StatisticsLane,          # Add statistics
        -10: FormattingLane,          # Format for output
    }

    # We don't need to implement process() as we're just coordinating lanes

# Run the pipeline
results = Lane.start("STUDENT_PROCESSING")

# Print the formatted results
print("=== STUDENT REPORTS ===")
for result in results:
    print(result)
    print("-" * 40)
```

## Database Example

This example demonstrates how to use Lane2Lane to process database records:

```python
from l2l import Lane, PrimaryLane, Subscriber
import sqlite3

# Create a simple database with some records
def create_test_db():
    conn = sqlite3.connect(':memory:')
    cursor = conn.cursor()
    cursor.execute('CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT, email TEXT)')
    cursor.execute('INSERT INTO users VALUES (1, "Alice", "alice@example.com")')
    cursor.execute('INSERT INTO users VALUES (2, "Bob", "bob@example.com")')
    cursor.execute('INSERT INTO users VALUES (3, "Charlie", "charlie@example.com")')
    conn.commit()
    return conn

# Subscriber that fetches records from the database
class DatabaseSubscriber(Subscriber):
    def __init__(self, primary_lane=None):
        super().__init__(primary_lane)
        self.conn = create_test_db()

    def get_payloads(self):
        cursor = self.conn.cursor()
        cursor.execute('SELECT id, name, email FROM users')

        for row in cursor.fetchall():
            yield {
                'id': row[0],
                'name': row[1],
                'email': row[2]
            }

# Processing lane that transforms the data
class TransformLane(Lane):
    def process(self, value):
        # Add a greeting message
        value['greeting'] = f"Hello, {value['name']}!"
        # Format the email for display
        value['contact'] = f"<{value['email']}>"
        yield value

# Output formatting lane
class FormatOutputLane(Lane):
    def process(self, value):
        output = (
            f"User ID: {value['id']}\n"
            f"{value['greeting']}\n"
            f"Contact: {value['contact']}"
        )
        yield output

# Main processing lane
class DatabaseProcessing(PrimaryLane):
    lanes = {
        -30: DatabaseSubscriber,
        -20: TransformLane,
        -10: FormatOutputLane,
    }

# Run the pipeline
results = Lane.start("DATABASE_PROCESSING")

# Print the results
for result in results:
    print(result)
    print("-" * 30)
```

## Error Handling Example

This example demonstrates how to handle errors in a Lane2Lane pipeline:

```python
from l2l import Lane, PrimaryLane, Subscriber
import random

# A subscriber that sometimes produces invalid data
class UnreliableDataSubscriber(Subscriber):
    def get_payloads(self):
        for i in range(5):
            # Sometimes produce invalid data
            if random.random() < 0.3:
                yield None  # Invalid data
            else:
                yield {"id": i, "value": random.randint(1, 100)}

# Validation lane that checks for valid data
class ValidationLane(Lane):
    def process(self, value):
        if value is None:
            raise ValueError("Invalid data: None value received")

        if not isinstance(value, dict):
            raise ValueError(f"Invalid data: expected dict, got {type(value)}")

        if "id" not in value or "value" not in value:
            raise ValueError(f"Invalid data: missing required fields in {value}")

        yield value

# A lane that wraps validation in error handling
class ErrorHandlingLane(Lane):
    lanes = {
        -10: ValidationLane,  # Validation happens before processing
    }

    def process(self, value):
        try:
            # Just pass through the value - validation happens in ValidationLane
            yield value
        except Exception as e:
            # Handle the error
            print(f"Error processing data: {e}")
            # Yield a default/fallback value
            yield {"id": -1, "value": 0, "error": str(e)}

# Processing lane
class ProcessingLane(Lane):
    def process(self, value):
        # Process the value
        if "error" in value:
            # This is an error record, just pass it through
            yield value
        else:
            # Double the value
            value["processed_value"] = value["value"] * 2
            yield value

# Primary lane
class ErrorHandlingPipeline(PrimaryLane):
    lanes = {
        -30: UnreliableDataSubscriber,
        -20: ErrorHandlingLane,
        -10: ProcessingLane,
    }

# Run the pipeline
results = Lane.start("ERROR_HANDLING_PIPELINE")

# Print the results
for result in results:
    if "error" in result:
        print(f"Error record: {result['error']}")
    else:
        print(f"Processed record: ID={result['id']}, Value={result['value']}, "
              f"Processed={result['processed_value']}")
```

These examples demonstrate different aspects of using Lane2Lane for data processing, working with external sources, and error handling.
