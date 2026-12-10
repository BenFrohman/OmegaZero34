# Official CI kernel certificate: run 47097099208 on commit e7b632c5

`kernel-certificate-run47097099208.zip` is the GitHub Actions artifact `kernel-certificate`
(artifact id 15715472004) from the push run of the workflow "Kernel certificate":

- Run: https://github.com/BenFrohman/OmegaZero34/actions/runs/47097099208 (conclusion: success)
- Commit: e7b632c596dc71869b0d8b7900d9f4015315e576 (master, "Merge pull request #8 from BenFrohman/ga50-ci-layout")
- Run date: 2026-12-03 05:33 CT (11:33 UTC)
- Artifact expires on GitHub: 2027-03-03
- Zip SHA-256: 878c4e56c5a3413c593b27eb9481989ddd29ec9bf677ccfe18d26b3e29c72664

The zip is committed byte-for-byte as GitHub produced it (downloaded from the artifact API; its
members were checked against `gh run download` of the same artifact). The Lean sources, lakefile,
lake-manifest.json and lean-toolchain at e7b632c5 are identical to those on `master` when this file was added.

Contents (8 files, unmodified; SHA-256 of each in `SHA256SUMS.txt`):
KernelCertificateAudit.lean, axioms.raw.txt, axioms.txt, build.log, environment.txt, leanchecker.txt, modules.txt, sorry-scan.txt.

Result lines, quoted from the files:
- environment.txt: `lean-toolchain: leanprover/lean4:v4.30.0-rc1`
- build.log: `Build completed successfully (3297 jobs).`
- sorry-scan.txt: `RESULT: 0 hits`
- axioms.txt: `AUDIT PASS: 160 theorems in 11 modules depend only on propext, Classical.choice, Quot.sound (or on no axioms)`
- leanchecker.txt: `RESULT: 12 of 12 modules replayed through the kernel, 0 failures`

Why a zip and not the extracted files: the artifact's generated `KernelCertificateAudit.lean`
has no module header and is not a built module, so committing it extracted would put an
unbuilt `.lean` file in the tree. The zip keeps every artifact file exactly as CI produced it.

The older certificate files elsewhere in certificates/ (run 37188807102, run 37195695316, run 43954562021) are unchanged and kept as history.
