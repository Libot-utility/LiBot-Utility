# GitHub Pages deployment – artifact collision fix

## Incident
A previous deployment run failed because `actions/deploy-pages` found two artifacts named `github-pages` in the same workflow run.

## Corrective change
The Pages workflow now assigns a unique artifact name using `${{ github.run_id }}-${{ github.run_attempt }}`. The upload step and deploy step use the exact same name through `artifact_name`.

## Verification
- Build and upload: passed in workflow run 44.
- Deploy: passed in workflow run 44.
- Historical failed runs remain immutable in GitHub Actions history; they are not evidence of a current deployment failure.

## Acceptance rule
A deployment is accepted only when the latest run from `main` completes both Build and Deploy successfully. A green build without a green Deploy is not a successful publication.
