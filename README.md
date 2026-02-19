# High-Performance C++ Task Execution Library

This project implements a high-performance C++ task execution library designed to efficiently run computational tasks on multi-core CPUs. It supports both synchronous data-parallel bulk task launches and asynchronous execution of complex task graphs with dependencies.

The library is inspired by industrial-strength parallel runtimes like Intel Thread Building Blocks (TBB) and ISPC, focusing on minimizing overhead and maximizing resource utilization.

## Key Features

*   **Synchronous Bulk Launch**: Execute thousands of independent tasks in parallel with a single API call, similar to `ispc` or CUDA kernels.
*   **Task Graph Execution**: Support for defining and executing tasks with complex dependencies (DAGs). The runtime ensures tasks only run when their dependencies are met.
*   **Dynamic Scheduling**: Tasks are dynamically assigned to worker threads to balance the load across all available CPU cores.
*   **Efficient Thread Pool**: Utilizes a pre-allocated pool of worker threads to avoid the overhead of repeated thread creation and destruction.
*   **Optimized Synchronization**: Implements smart sleeping mechanisms using condition variables to pause worker threads when no work is available, preventing wasted CPU cycles and energy.

## Architecture & Implementation

The core of the library is a `TaskSystem` that manages a pool of worker threads.

### Thread Management
Unlike a simple `spawn-and-forget` model, this library maintains a persistent pool of threads.
*   **Spinning vs. Sleeping**: Initial implementations used spin-loops for low latency but high CPU usage. The final optimized version uses `std::condition_variable` to put threads to sleep when the ready queue is empty, waking them only when new work arrives or dependencies are resolved.

### Dependency Handling
For tasks with dependencies (Part B), the system tracks the state of each bulk task launch.
*   **Ready Queue**: tasks that have all dependencies satisfied are pushed here.
*   **Work Queue**: tasks waiting on dependencies reside here.
*   **Completion Tracking**: An atomic counter tracks completed tasks. When a task batch finishes, the system checks the Work Queue to promote any newly runnable tasks to the Ready Queue.

<p align="center">
    <img src="figs/task_graph.png" alt="Task Graph Visualization" width="500">
    <br>
    <em>Figure: Visualization of a task dependency graph supported by the runtime.</em>
</p>

## Performance

The library demonstrates significant speedups on multi-core systems compared to serial execution.

*   **Scalability**: Near-linear speedup for compute-bound workloads (e.g., Mandelbrot set generation).
*   **Efficiency**: Low overhead for lightweight tasks due to thread pooling.
*   **Responsiveness**: Asynchronous API allows the main thread to continue processing while tasks run in the background.

## Build and Run

The project is built using `Make`.

### Prerequisites
*   G++ compiler with C++11 support.
*   Make.
*   Python 3 (for running the test harness).

### Compilation
To compile the project, run:

```bash
cd part_b
make
```

### Running Tests
The project includes a comprehensive test suite to verify correctness and performance.

Run a specific test:
```bash
./runtasks -n 8 super_super_light_async
```

Run the full test harness (requires Python):
```bash
python3 ../tests/run_test_harness.py -n 8 -a
```

## Directory Structure
*   `part_a/`: Implementations of synchronous bulk task launch (Parallel Spawn, Thread Pool Spinning).
*   `part_b/`: Advanced implementation supporting task graphs and sleeping threads.
*   `common/`: Shared utilities and helper classes.
*   `tests/`: Unit tests and performance benchmarks.
