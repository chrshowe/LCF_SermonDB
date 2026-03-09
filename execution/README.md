# Execution Directory

This directory contains **Layer 3** of the 3-layer architecture: **Deterministic Python scripts** that do the actual work.

## Purpose

Execution scripts handle:
- API calls to external services
- Data processing and transformation
- File operations (read, write, parse)
- Database interactions
- Any deterministic, repeatable tasks

## Why Scripts Instead of AI?

**Reliability through determinism:**
- 90% accuracy per step = 59% success over 5 steps
- Python code is 100% reliable when tested
- AI (Layer 2) focuses on decision-making, not execution
- Errors are easier to debug and fix

## Script Guidelines

### 1. Single Responsibility
Each script should do ONE thing well.

### 2. Command-Line Interface
Use `argparse` for clear, documented parameters:

```python
import argparse

def main():
    parser = argparse.ArgumentParser(description='What this script does')
    parser.add_argument('--input', required=True, help='Input file path')
    parser.add_argument('--output', required=True, help='Output file path')
    args = parser.parse_args()

    # Script logic here

if __name__ == '__main__':
    main()
```

### 3. Error Handling
Fail fast with clear error messages:

```python
if not os.path.exists(input_file):
    print(f"Error: Input file not found: {input_file}")
    sys.exit(1)
```

### 4. Documentation
Include docstrings and comments:

```python
def process_data(data):
    """
    Process raw data into structured format.

    Args:
        data (dict): Raw data from API

    Returns:
        dict: Processed data with normalized fields
    """
    # Implementation
```

### 5. Environment Variables
Use `.env` for API keys and sensitive data:

```python
from dotenv import load_dotenv
import os

load_dotenv()
API_KEY = os.getenv('API_KEY')
```

## Testing

Test scripts independently:
```bash
python execution/my_script.py --arg value
```

Verify:
- ✅ Correct output
- ✅ Error handling works
- ✅ API calls succeed
- ✅ Edge cases handled

## Naming Convention

Use descriptive, snake_case names:
- ✅ `scrape_single_site.py`
- ✅ `export_to_sheets.py`
- ✅ `parse_property_data.py`
- ❌ `script1.py`
- ❌ `utils.py`

## Dependencies

Document requirements in project root or script header:
```python
# Requirements: requests, beautifulsoup4, python-dotenv
```

## Self-Annealing

When scripts fail:
1. Fix the bug
2. Test the fix
3. Update the corresponding directive with what was learned
4. System is now stronger
