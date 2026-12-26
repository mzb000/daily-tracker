# Security Policy

## Supported versions

Security fixes are applied to the latest version of the notebooks and supporting files on the `main` branch. Older snapshots, forks and copied notebooks may not receive fixes.

## Reporting a vulnerability

Please do not open a public issue for a vulnerability, an exposed credential or private data in a notebook or dataset.

Contact the maintainer through a private channel listed on their GitHub profile. If GitHub private vulnerability reporting is enabled for this repository, you can also use the **Report a vulnerability** option in the repository Security tab.

Include:

- the notebook, script or dependency affected;
- the commit or date when you found the problem;
- steps that reproduce it with sample data;
- the impact you believe it has;
- any suggested fix, if you have one.

Do not include real API keys, passwords, personal datasets or other private information in the report. If a credential may have been exposed, rotate or revoke it before reporting the exposure.

## Notebook and dependency safety

Notebooks can run arbitrary code and may download datasets or model files. Review code before running it, use a virtual environment where practical, and treat dataset and model downloads from outside this repository as untrusted until you have checked their source.

## Disclosure

Please allow the maintainer a reasonable opportunity to investigate and publish a fix before disclosing details publicly. The maintainer may credit reporters in the fix or release notes when the reporter agrees.
