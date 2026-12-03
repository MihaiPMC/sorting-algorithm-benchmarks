# Sorting algorithm benchmarks

A C++20 benchmark for sorting algorithms such as radix sort, merge sort, shell sort, counting sort, heapsort, and several quicksort variants. It compares elapsed time, operations, and comparisons across nine input scenarios.

## Build and run

Use GCC with C++20 support and CMake 3.30 or newer. From the repository root:

```sh
cmake -S . -B build -DCMAKE_CXX_COMPILER=g++
cmake --build build
./bin/analizaSortari
```

On Windows with MinGW, use the generated `bin/analizaSortari.exe` or the Windows-specific Makefile. Several scenarios use 100 million values and may require several GiB of RAM and a long runtime. The benchmark writes new CSV files to the current working directory.

## Results

See the [sample CSV files and charts](results/) and the [project presentation](docs/sorting-benchmarks.pdf). To plot a new run:

```sh
python3 -m pip install -r requirements.txt
python3 grafic.py
```

Pass a directory such as `results` to plot CSV files from that directory. The script writes the corresponding PNG beside each CSV.
