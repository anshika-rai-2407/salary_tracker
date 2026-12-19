# Salary Tracker

A small Python employee model that assigns a base salary by job level and validates changes to employee attributes.

## Features
- Store an employee's name, level, and salary.
- Set a base salary according to the selected level.
- Validate attribute types and allowed job levels.
- Prevent changing an employee to a lower level.
- Reject salary values below the configured base for the current level.
- Display employee information with string representations.

## Salary levels in the example

| Level | Base salary (illustrative units) |
|---|---:|
| Trainee | 1,000 |
| Junior | 2,000 |
| Mid-level | 3,000 |
| Senior | 4,000 |

These are exercise values, not real compensation benchmarks.

## Concepts demonstrated
- Classes and instance attributes
- Properties and setter methods
- Type and value validation with TypeError and ValueError
- Class attributes for shared salary-level data
- __str__ and __repr__
- Encapsulation and conditional logic

## Requirements
- Python 3.8 or later
- No third-party packages

## Run
```bash
python salary_tracker.py
```

## Project structure
```text
salary_tracker/
├── salary_tracker.py
└── README.md
```

## Scope
This is an in-memory OOP exercise. It does not connect to payroll systems, store employee records permanently, or calculate taxes and deductions.
