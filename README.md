# Two real conductivity measurements or one complex measurement can rule out three layer directions

[Dylan Taylor](https://orcid.org/0009-0002-2407-2482) · Independent researcher · 31 December 2026

**[Read the preprint](Paper-A.pdf)** &nbsp; · &nbsp; [Verification package](Paper-A-v1.zip) &nbsp; · &nbsp; [Replication data and checksums](https://github.com/DTaylor2027/conductivity-measurements/releases/tag/v1)

## Main results

A finite isotropic laminate in three dimensions can be distinguished from every laminate using at most three layer directions. Two suitably placed real readings at opposite-sign offsets suffice. One complex reading also suffices. The same target works for all four experiments, including the two positive-offset experiments below.

| Volume fraction of the competitor | Minimum number of positive readings | Offsets for sufficiently small t |
|---|---:|---|
| Prescribed to equal the target fraction | 2 | t, 2t |
| Free | 3 | t, 2t, 3t |

One real reading of a scalar target always admits an orthogonal match at the same fraction with depth at most six. The small-contrast separation bounds are fourth order. They give mathematical distinguishability and can be very small.

## Evidence and limitations

Pages 2–3 summarize the results. Section 9 proves the positive measurement counts. Section 14 maps the main measurement statements to their Lean declarations. The joint theorem covers finite targets. The periodic reduction assumes analytic identities for the cell and a separate fixed-fraction separation result. The acknowledgments on page 41 describe the contributions of AI tools.

## Reproduce the checks

Download the seven named assets from the [v1 release](https://github.com/DTaylor2027/conductivity-measurements/releases/tag/v1) into one folder. Use `Paper-A-v1.zip` for the LaTeX sources, figures, proof note, Lean 4.37.1 files, Python checks and logs. The automatically generated GitHub source archives contain a copy of this ZIP. The release also supplies all the data needed for verification. References in the ZIP to Harvard Dataverse describe a planned deposit. No dataset DOI is needed.

| Download | Contents |
|---|---|
| [Paper-A.pdf](Paper-A.pdf) | 41-page preprint |
| [Paper-A-v1.zip](Paper-A-v1.zip) | Manuscript, formal proofs and verification code |
| [SHA256SUMS](SHA256SUMS) | Checksums for the PDF and ZIP |
| [Paper-A-data-v1.tar.gz](https://github.com/DTaylor2027/conductivity-measurements/releases/download/v1/Paper-A-data-v1.tar.gz) | Three inputs for the verification scripts |
| [mesh-ratios-v1.json](https://github.com/DTaylor2027/conductivity-measurements/releases/download/v1/mesh-ratios-v1.json) | Exact moments and ratio enclosures for 18 constructions |
| [README.txt](https://github.com/DTaylor2027/conductivity-measurements/releases/download/v1/README.txt) | Data definitions and provenance |
| [SHA256SUMS.txt](https://github.com/DTaylor2027/conductivity-measurements/releases/download/v1/SHA256SUMS.txt) | Checksums for the data and data guide |

With Python 3.12, check the downloads and the internal manifests. Leave the data tarball compressed.

```sh
shasum -a 256 -c SHA256SUMS
shasum -a 256 -c SHA256SUMS.txt
unzip Paper-A-v1.zip
cd Paper-A-v1
python3 -B check.py --data ../Paper-A-data-v1.tar.gz --manifest
```

To run the numerical and symbolic checks, use a fresh virtual environment and a new output directory.

```sh
python3 -m venv ../paper-env
../paper-env/bin/python -m pip install -r requirements-checks.txt
../paper-env/bin/python -B check.py --data ../Paper-A-data-v1.tar.gz --out ../paper-run
```

The README inside the ZIP gives separate instructions for replaying the Lean proofs and rebuilding the PDF.

## Citation and license

Dylan Taylor (2026). *Two real conductivity measurements or one complex measurement can rule out three layer directions*. [Preprint, v1](https://github.com/DTaylor2027/conductivity-measurements/releases/tag/v1).

© 2026 Dylan Taylor. The v1 preprint and its original figures are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). This grant covers the paper wherever it appears in this release. It excludes the software, replication data and third-party material.
