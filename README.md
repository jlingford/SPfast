
# SPfast: Ultra-fast and highly sensitive protein structure alignment with segment-level representations and block-sparse optimization

<p align="center"><img src=".github/results.png" height="80%" width="80%"></p>

# Contents

- [Demo](#demo)
- [Setup](#setup)
- [Usage](#usage)
- [Parameters](#parameters)
- [Output Formats](#output-formats)
- [PyMOL Plugin](#pymol-plugin)
- [References](#references)

## Demo

|   Notebook                                                                                                                   | Data                                                                                 | Description                                                                                |
|:-----------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
|[Structure search](https://colab.research.google.com/github/tlitfin/SPfast/blob/main/notebooks/SPfast_AFDB_clusters_db.ipynb) | [afdb-clu.db](https://spfast.tomlitfin.workers.dev/afdb-clu.db.tar.gz) (6GB)<br>[BFVD.db](https://spfast.tomlitfin.workers.dev/BFVD.db.tar.gz) (670MB)         | Search structure database of predicted cluster representatives                                     |
|[PFAM annotation](https://colab.research.google.com/github/tlitfin/SPfast/blob/main/notebooks/SPfast_AFDB_clusters_PFAM.ipynb)  | [afdb-clu-annot.db](https://spfast.tomlitfin.workers.dev/afdb-clu-annot.db.tar.gz) (2GB) | Annotate function by structure-based search of 375k curated AFDB clusters PFAM annotations |

**Note:** SPfast is suited to multi-core CPUs and not optimized for colab execution

## Installation

1. Clone this repository

    ```
    git clone https://github.com/tlitfin/SPfast.git
    cd SPfast
    ```

1. Create python environment to process PDB format structures to SPfast-compatible structure files

    ```bash
    conda create -n SPfast
    conda activate SPfast
    conda install pybind11 scikit-learn biopython numpy parallel dssp python=3.8 -c conda-forge
    ```

This will install the `mkdssp` binary and dictionaries needed for the secondary structure labels.
NOTE: results in the paper were produced with legacy dssp-2.0.4-linux-amd64, which can be downloaded with:

    ```bash
    wget https://github.com/PDB-REDO/dssp/releases/download/v4.4.0/mkdssp-4.4.0-linux-x64 && chmod +x mkdssp-4.4.0-linux-x64
    ```

1. Install SPlib python library

    ```bash
    pip install -e .
    ```

    - **NOTE:** Python bindings are provided in SPlib but are not suitable for efficient database search

1. Compile SPfast and prepare_bin binaries

    ```bash
    cd src
    make gnu
    cd ..
    ```

## Usage

### 1. Preprocess structures

#### 1.1. Generate secondary structure labels with DSSP

The `mkdssp` program is used here to read input structure files and output .dssp files with secondary structure information.
This step can be rather slow, so using gnu-parallel here can speed things up by spawning each run of `mkdssp` as a separate job. For example, running something like:

```bash
# assume ./input/ contains a directory of your .cif files

# create a subdirectory within your input directory
mkdir -p ./input/dssp/

# run mkdssp in parallel. Speed scales with a multi-core CPU
parallel "mkdssp {} ./input/dssp/{/.}.dssp" ::: ./input/*.cif

# this outputs .dssp files within the ./input/dssp directory
```

#### 1.2. Precompute representative pseudoatoms

Next, we need to convert structure files into `.ideal` files, which contain representative pseudoatoms.
This requires passing in a directory containing structure files (`--sdir`), the suffix for the structure files (`--structure_suffix`),
the directory of DSSP files made in the previous step (`--dssdir`), the path to the output directory (`--odir`), and a positional argument
pointing to a file containing a list of structure names to be computed (e.g., `struct_list.txt`).

This structure list file should contain a newline separated list of structure file basenames.
In other words, file names without the file extension (i.e., no `.pdb` or `.cif`) and without a path.

```bash
mkdir -p output

python ./utils/idealize.py \
    --sdir ./input/ \
    --structure_suffix cif \
    --dssdir ./input/dssp/ \
    --odir ./output/ \
    struct_list.txt
```

The output directory is populated with `.ideal` files

#### 1.3. Convert pseudoatom files to binary

The `.ideal` files then must be converted to binary files (`.ideal.bin`) with:

```bash
# Convert to binary format
./src/prepare_bin.gnu \
    -qlist ./output \
    struct_list.txt .ideal
```

Where `-qlist` accepts the directory path containing the `.ideal` files, and the two positional arguments accept the structure list and the file extension suffix (i.e., `.ideal`) respectively.

**Alternatively**,

```bash
# Database format to avoid many small files
./src/prepare_bin.gnu \
    -qlist ./output/ struct_list.txt .ideal \
    -tdb ./output/ \
    > db.index

# Extract entries from database
./src/extract_bin.gnu db.index ./output -qlist struct_list.txt .ideal
```

### 2. Structure Search

```bash
# Search all-vs-all
./src/SPfast.gnu \
    -qlist ./output struct_list.txt .ideal.bin \
    -tlist ./output struct_list.txt .ideal.bin

# Search against database
./src/SPfast.gnu -q ideal/d1ktga_.ideal.bin -tdb example.db

# Search a list of pairs
./src/SPfast.gnu -plist example_pairs -idir ideal/
```

Both query and database entries can be provided with flags or as positional arguments:

```bash
SPfast.gnu -qlist /path/to/ id_list .suffix -tlist /path/to/ id_list .suffix
SPfast.gnu -q /path/to/id.suffix -t /path/to/id.suffix
SPfast.gnu /path/to/id.suffix /path/to/id.suffix
```

## Parameters

Note: The most impactful parameters for improving sensitivity are ssprefcut >> coarsecut > finalgap0 > convergence_criterion > segcut ~ riters

- **-SPscore**:
Use original SPscore parameters rather than newly optimized parameters.
- **-ssprefcut**: Default: 0.35\
Threshold for SS-segment based alignment prefilter. (Not very impactful unless used in conjunction with -singledom)
- **-coarsecut**: Default: -1.0\
Threshold for coarse-grained segment-based SPscore filter.
- **-singledom**:\
Indicator that alignments are between single domains. (Allows strict pre-filtering based on SS)
- **-finalgap0**: Default: 0.2\
Gap open penalty for final alignment. (Must be >0. Unlikely to be effective if >0.5 since 0.5 is used for intermediate steps). Larger values produce better local alignments.
- **-convergence_criterion**: Default: 0.05\
Amount of improvement over best alignment required to stop iterating between alignment and superimposing.
- **-segcut**: Default: 5.0\
Maxmimum RMSD between seed fragments. (higher threshold means increased sensitivity and slower execution)
- **-riters**: Default: 1\
Number of superimposing iterations to convergence for a given alignment

## Reporting

- **-iprint 1**:
Display alignment scores only
- **-iprint 2**
Display alignment scores and transformation matrix
- **-iprint 3**
Display alignment scores, transformation matrix and alignment
- **-reportcutoff**
Filter output results by minimum score threshold

## PyMOL Plugin

We have included a PyMOL plugin to enable pairwise alignment within PyMOL similar to builtin align/cealign functionality. The plugin can be installed with the Plugin Manager using the URL of this repository and the SPfast.py script. SPlib *must* be first installed with pip.\
The alignment can be conducted within the PyMOL terminal with the following syntax:

```
SPfast moving.pdb stationary.pdb
```

## References

If you use this tool, please cite:

- Litfin, T, Zhou, Y, von Itzstein, M. (2025). Ultra-fast and highly sensitive protein structure alignment with segment-level representations and block-sparse optimization. bioRxiv. doi:10.1101/2025.03.14.643159.

The source code is adapted from:

- Yang, Y, Zhan, J, Zhao, H & Zhou, Y. (2012).
A new size-independent score for pairwise protein structure alignment and its application to structure classification and nucleic-acid binding prediction.
Proteins. 80(8), 2080-2088.

Optimum rotations are computed using the implementation described in:

- Theobald, D. (2005).
Rapid calculation of RMSD using a quaternion-based characteristic polynomial.
Acta Crystallographica A. 61(4), 478-480.

- Liu, P, Agrafiotis, D & Theobald, D. (2009).
Fast determination of the optimal rotational matrix for macromolecular superpositions.
Journal of Computational Chemistry. 31(7). 1561-1563.

Reference data is described:

- Barrio-Hernandez, I., Yeo, J., Jänes, J. et al. (2023). Clustering predicted structures at the scale of the known protein universe. Nature. 622, 637–645.
