# Creative Notes

Decision: commit the raw `World/` directory to GitHub (no Git LFS) since it's small (~11 MB).
If the world grows beyond GitHub's normal limits, switch to:
- Git LFS for `World/region/**/*.mca`, or
- Compressed periodic backups in `backups/` tracked via LFS, or
- Offloading backups to object storage (S3/R2) and storing only metadata in Git.


