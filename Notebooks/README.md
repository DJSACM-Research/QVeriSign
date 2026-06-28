# Notebook Organization

The notebooks in this directory are organized according to the experimental workflow used during evaluation of the protocol.

Each notebook focuses on a single aspect of the system and contains all code required to reproduce the corresponding experiment. This separation helps to improve readability and simplify result reproduction while making easier to inspect indivisually.

## Reproducibility

All experiments were executed using the software versions listed in the repository's `requirements.txt` file.

To reproduce a figure or result, execute the relevant notebook from top to bottom without skipping cells.

## Generated Outputs

Most notebooks produce:

* Console summaries
* Statistical measurements
* Experimental plots

## Notes

Some experiments rely on randomized simulations. Minor numerical variations between runs are expected due to sampling effects, but overall trends and conclusions should remain consistent.

