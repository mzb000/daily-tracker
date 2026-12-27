# Troubleshooting

This guide covers common problems when running the Machine Learning and Data Science Daily Lab notebooks.

## Dependencies do not install

- Use a fresh Python virtual environment and install the pinned versions with pip install -r requirements.txt.
- PyTorch is a large download and only one notebook needs it. Remove torch from requirements.txt if you do not plan to run that notebook.
- Read the first pip error carefully. A failed build usually points to a missing system compiler or an unsupported Python version.

## A notebook cell fails with ModuleNotFoundError

- Confirm that Jupyter is using the same environment where you installed requirements.txt.
- Restart the kernel after installing a package, then run the import cell again.
- Run cells from the top of the notebook so earlier definitions are available.

## Results differ from the notebook

- Check whether the notebook sets a random seed and whether you ran every cell in order.
- Small numeric differences can come from different library versions or hardware. Compare the shape and direction of the result before assuming a bug.
- Restart the kernel and run the whole notebook once to rule out stale state.

## Still stuck

Open an issue with the notebook path, your Python version, the cell that failed and the full error message.
