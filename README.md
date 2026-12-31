# Two real conductivity measurements or one complex measurement can rule out three layer directions

[Dylan Taylor](https://orcid.org/0009-0002-2407-2482) · Independent researcher · 31 December 2026

**[Read the preprint](Paper-A.pdf)** &nbsp; · &nbsp; [Verification package](Paper-A-v1.zip) &nbsp; · &nbsp; [SHA-256 checksums](SHA256SUMS)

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

The ZIP contains the preprint, LaTeX sources, figures, six-page proof note, Lean 4.37.1 sources, Python checks and verification logs. The numerical replication data are intended for Harvard Dataverse. The dataset DOI is pending. No identifier has been assigned to this paper in this repository.

Download the three files below into one folder and check their integrity. After extracting the verification ZIP, the source-only check uses Python 3.12 and the standard library.

```sh
shasum -a 256 -c SHA256SUMS
unzip Paper-A-v1.zip
cd Paper-A-v1
python3 -B check.py --manifest
```

Once the companion data are available, place `Paper-A-data-v1.tar.gz` alongside the extracted folder. Install the dependencies in `requirements-checks.txt`. From `Paper-A-v1/` run

```sh
python3 -B check.py --data ../Paper-A-data-v1.tar.gz --out ../paper-run
```

The command checks the files and runs the numerical and symbolic verification in a fresh working directory. The README inside the ZIP describes the separate Lean and LaTeX builds.

| File | Contents |
|---|---|
| [Paper-A.pdf](Paper-A.pdf) | 41-page manuscript |
| [Paper-A-v1.zip](Paper-A-v1.zip) | Proofs, sources, verification code and documentation |
| [SHA256SUMS](SHA256SUMS) | Checksums of the PDF and ZIP |
