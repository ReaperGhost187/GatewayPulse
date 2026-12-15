# Gateway Pulse agent instructions

GitHub is the source of truth: [ReaperGhost187/GatewayPulse](https://github.com/ReaperGhost187/GatewayPulse).

The live registry is [`docs/PROJECT-REGISTRY.md`](docs/PROJECT-REGISTRY.md). Read it before changing code, tags, or the gateway. Production today is **v1.2.29** (`50668e90a54e5dabaee65322182ef2bddbc4b276`, tag `v1.2.29`). Do not deploy v1.2.26, v1.2.28, or any older tag over it.

## Development

- Inspect the repository, branches, tags, and the production version in the registry before editing.
- Reconcile production, the local tree, and GitHub before making changes.
- Keep existing behavior and leave uncommitted user changes in place.
- Use a dedicated branch for substantial work.
- Follow the patterns already in the project.
- Write commits that say what changed and why.

## Production release

1. Confirm the production baseline in the registry.
2. Implement and document the change.
3. Run the applicable build, tests, and functional checks.
4. Bump the version in `GatewayPulse.iss` using the existing `v1.2.x` sequence.
5. Commit the exact source that will be deployed.
6. Deploy that commit. Do not deploy a dirty tree.
7. Verify production. A release is not complete until this passes.
8. Tag that verified commit. Never move or reuse an existing tag.
9. Push the verified commit and tag.
10. Publish a GitHub release with notes and the installer or binaries that were verified.
11. Confirm the commit, tag, and release exist on GitHub.
12. Record the rollback steps in the registry and deployment notes.

v1.2.29 is the running production build. A later docs commit on `release/v1.2.29` is not part of that binary. Do not redeploy an older commit over it.

## Never

- Leave production running uncommitted or undocumented source.
- Overwrite a release tag.
- Force-push `main`.
- Downgrade production without an explicit request. v1.2.26 is not a downgrade path.
- Commit credentials, API keys, tokens, or private station data.
- Call a release done before production verification.
- Discard uncommitted work without an explicit request.
- Change gateway services, radio apps, or other production infrastructure outside the requested scope.

Radio operation stays up during Gateway Pulse work. Do not stop RMS Trimode, RMS Relay, ARDOP, VARA, or PACTOR unless the operator asks.

## Release report

Previous version, new version, commit SHA, tag, GitHub release URL, tests and verification, deployment status, known issues, and rollback steps.
