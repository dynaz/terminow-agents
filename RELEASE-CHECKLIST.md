# Release checklist

For each supported platform, independently verify:

- [ ] Exact package version, file integrity and release provenance.
- [ ] Native clean install, update, rollback and uninstall.
- [ ] Least-privilege runtime and explicit session pairing.
- [ ] Clear behavior for offline, revoked, interrupted and duplicate operations.
- [ ] Compatible platform versions and architectures, documented with actual test evidence.
- [ ] Applicable platform signing and distribution requirements.
- [ ] Release review and approval before public publication.

A source candidate or isolated test is not a production release. Publish only reviewed, approved distribution artifacts. Do not include credentials, private configuration, user data or internal test logs.
