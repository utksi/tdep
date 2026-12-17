# Benchmark cells

Input files for cells too large perhaps to sit in `tests/`. This branch is the code
branch plus this directory:

    git clone --branch fix/matrix-element-contraction-data --single-branch --depth 1 \
        https://github.com/utksi/tdep.git tdep-bench
    cd tdep-bench && ./build_things.sh

## Tl3VSe4

8 atoms in the primitive cell, 24 modes. Supercell 3x3x3 (216 atoms), second-order cutoff 7.70 A. Force constants courtesy of Dr. Ashis Kundu (LiU).

Run from a directory holding the `infile.*` files, 64 ranks throughout:

    mpirun -np 64 thermal_conductivity -qg 12 12 12 --integrationtype 2 --seed 999999 --temperature 300
    mpirun -np 64 thermal_conductivity -qg 16 16 16 --integrationtype 2 --seed 999999 --temperature 300
    mpirun -np 64 thermal_conductivity --fourthorder -qg 6 6 6 --integrationtype 2 --seed 999999 --temperature 300
    mpirun -np 64 lineshape --path -nq 25 --temperature 300 -qg 8 8 8
    mpirun -np 64 lineshape --path -nq 25 --temperature 300 -qg 8 8 8 --fourthorder
    mpirun -np 64 anharmonic_free_energy -qgh 8 8 8 -qg3ph 6 6 6 -qg4ph 4 4 4 --temperature 300

added for the review reply:

    mpirun -np 64 thermal_conductivity --fourthorder -qg 6 6 6 -qg4ph 4 4 4 --integrationtype 2 --seed 999999 --temperature 300
    mpirun -np 64 lineshape -qg 8 8 8 --temperature 300
    mpirun -np 64 lineshape -qg 8 8 8 --temperature 300 --qpoint 0.1 0.2 0.3
    mpirun -np 64 lineshape -qg 8 8 8 --temperature 300 --qpoint 0.1 0.2 0.3 --fourthorder

the free energy also at 1 rank (same arguments), and the first command at 16, 128 and 256 ranks for the rank table.

