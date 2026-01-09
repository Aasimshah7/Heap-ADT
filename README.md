# Heap ADT – Event Scheduling System

A generic **Heap Abstract Data Type (ADT)** implemented in Java using a min-heap, applied to a priority-based **event scheduling system**. Designed to demonstrate efficient time-based scheduling with real-world relevance such as hospital triage and event-driven simulations.

## Features
- Generic `Heap<T>` implementation using `ArrayList`
- Min-heap with custom comparison logic
- Efficient operations:
  - Insert: `O(log n)`
  - Extract Min: `O(log n)`
  - Peek: `O(1)`
- Tie-breaking via insertion order for deterministic behavior
- Dynamic event arrival support during processing

## Core Components
- **Heap<T>** – Generic min-heap ADT with heapify operations
- **Event** – Represents a scheduled event (timestamp, description, insertion ID)
- **EventScheduler** – Manages scheduling and execution of events using the heap

## Use Case
Events are processed in ascending timestamp order. If multiple events share the same timestamp, they are processed in the order they were added. This mirrors real-world systems like hospital triage, task schedulers, and simulations.

## Testing & Evaluation
- Unit tests for heap and scheduler correctness
- Edge case handling (empty heap, batching)
- Stress tested with up to **1,000,000 events**
- CSV-based real-life scenario simulation

## Technologies
- Java
- JUnit (testing)
- ArrayList-backed heap implementation

## Future Improvements
- Severity-based prioritization
- Persistent storage for large datasets
- Alternative heap implementations (e.g., Fibonacci Heap)
