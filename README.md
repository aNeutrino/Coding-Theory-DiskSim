# DiskSim - QC-LDPC Coding Theory Disk Simulator

A C++ simulation tool for analyzing Quasi-Cyclic Low-Density Parity-Check (QC-LDPC) codes in distributed storage systems with disk failures.

## Description

This project simulates a distributed storage system using QC-LDPC error-correcting codes to handle disk failures. The simulator evaluates two decoding strategies:
- **Peeling Decoder**: An efficient iterative algorithm for erasure decoding
- **Gaussian Elimination Decoder**: A fallback method for cases where peeling fails

### Key Features

- **QC-LDPC Code Implementation**: Uses a (156, 117) QC-LDPC code with circulant block size M=13
- **Dual Erasure Scenarios**:
  - Random erasure patterns (uniform distribution)
  - Softmax-based non-uniform erasure patterns (simulating heterogeneous disk access)
- **Parallel Simulation**: OpenMP support for multi-threaded execution
- **Performance Metrics**: Compares decoding success rates across different numbers of failed disks
- **CSV Output**: Exports simulation results for analysis and visualization

### Technical Details

- **Codeword length (n)**: 156 disks
- **Information length (k)**: 117 data disks
- **Circulant block size (M)**: 13
- **Base matrix dimensions**: 3 × 12
- **Simulation range**: 1 to 78 disk failures (up to 50% of total disks)
- **Simulations per configuration**: 10,000 trials

## Requirements

### Compiler
- C++14 compatible compiler or later
- GCC 5.0+ or Clang 3.4+ (on Linux)
- MSVC 2015+ (on Windows with Visual Studio)

### Optional
- OpenMP support (for parallel execution)

## Build Instructions

### Windows (Visual Studio)

1. **Open the solution**:
   ```
   Open DiskSim.sln in Visual Studio 2017 or later
   ```

2. **Select build configuration**:
   - Choose `Release|x64` for optimized builds
   - Or `Debug|x64` for debugging

3. **Build the project**:
   - Press `Ctrl+Shift+B` or
   - Menu: `Build` → `Build Solution`

4. **Executable location**:
   ```
   DiskSim/x64/Release/DiskSim.exe  (Release build)
   DiskSim/x64/Debug/DiskSim.exe    (Debug build)
   ```

### Linux/macOS (GCC/Clang with Make)

1. **Navigate to the DiskSim directory**:
   ```bash
   cd DiskSim
   ```

2. **Compile with OpenMP support** (recommended):
   ```bash
   g++ -std=c++14 -O3 -fopenmp -o DiskSim \
       Main.cpp Code.cpp Decoder.cpp QC_LDPC_Code.cpp LinAlgUtil.cpp
   ```

3. **Compile without OpenMP** (if OpenMP is not available):
   ```bash
   g++ -std=c++14 -O3 -o DiskSim \
       Main.cpp Code.cpp Decoder.cpp QC_LDPC_Code.cpp LinAlgUtil.cpp
   ```

   For Clang:
   ```bash
   clang++ -std=c++14 -O3 -Xpreprocessor -fopenmp -lomp -o DiskSim \
       Main.cpp Code.cpp Decoder.cpp QC_LDPC_Code.cpp LinAlgUtil.cpp
   ```


## Run Instructions

### Running the Simulation

1. **Navigate to the executable directory**:
   
2. **execute the binary**

3. **Monitor progress**:
   The program will output progress messages like:
   ```
   Completed simulation for 1 disks switched off.
   Completed simulation for 2 disks switched off.
   ...
   Simulation complete. Results saved to gen_results.csv
   ```

### Output

The simulation generates a CSV file: `gen_results.csv`

**Format**:
```csv
# disks switched off,Peeling_random,GE_random,Peeling_normal_distribution,GE_normal_distribution
1,0.001234,0.000045,0.001567,0.000067
2,0.003456,0.000234,0.004123,0.000345
...
```

**Columns**:
- `# disks switched off`: Number of failed disks
- `Peeling_random`: Peeling failure rate (random erasures)
- `GE_random`: Gaussian elimination failure rate (random erasures)
- `Peeling_normal_distribution`: Peeling failure rate (softmax distribution)
- `GE_normal_distribution`: GE failure rate (softmax distribution)

### Performance Optimization

For faster execution with OpenMP:
- Ensure the build includes OpenMP support
- Set the number of threads (optional default uses all available cores):
  ```bash
  export OMP_NUM_THREADS=8  # Linux/macOS
  set OMP_NUM_THREADS=8     # Windows
  ```


## Benchmarks

Performance results on different hardware configurations (using all available cores):

- **Server (AMD EPYC 9254 24-Core Processor)**: 8.123 seconds
- **Tuxedo 14" Laptop (AMD Ryzen AI 9 HX 370 w/ Radeon 890M)**: 13.159 seconds
- **MiniPC (13th Gen Intel Core i9-13900H)**: 20.624 seconds

*Note: Times may vary based on thread count, system load, and NUMA configuration. For multi-NUMA systems, use `numactl --interleave=all` for optimal performance.*

### Modifying Simulation Parameters

Edit [Main.cpp](DiskSim/Main.cpp) to adjust:
- `numSimulations`: Number of trials per configuration (default: 10,000)
- `e_min`, `e_max`: Range of disk failures to simulate
- Base matrix `W`: Change the QC-LDPC code structure

After modifications, rebuild the project.

## Project Structure

```
.
├── DiskSim.sln                    # Visual Studio solution file
├── DiskSim/
│   ├── Main.cpp                   # Main simulation entry point
│   ├── Code.h/cpp                 # Abstract base class for error-correcting codes
│   ├── QC_LDPC_Code.h/cpp         # QC-LDPC code implementation
│   ├── Decoder.h/cpp              # Peeling and GE decoding algorithms
│   ├── LinAlgUtil.h/cpp           # Linear algebra utilities (GF(2))
│   ├── DiskSim.vcxproj            # Visual Studio project file
│   └── gen_results.csv            # Output file (generated after run)
└── README.md                      # This file
```

## License

This project is for educational and research purposes in coding theory and distributed storage systems.

## Authors

Karl-Kristjan Puusepp

## References

- QC-LDPC codes for distributed storage
- Peeling decoding algorithms
- Erasure coding theory
