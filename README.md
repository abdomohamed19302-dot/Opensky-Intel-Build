# Opensky Intel Build

Unofficial, local-development Intel macOS package of [Opensky](https://github.com/saadkamal/opensky), built from the upstream MIT-licensed source.

Source: upstream v0.9.18, commit `84b73fba3e4b82ebfff777848c0716fd1aa8a20d`. The workflow uses an Intel macOS 26 GitHub-hosted runner, builds the upstream native speech and local-model servers, and packages the x86_64 Electron app.

This is a development build, not a release signed or notarized by the upstream publisher. Verify the build logs and SHA-256 before using. Do not test with sensitive accounts or grant privileged desktop permissions until local testing is complete.

No authentication secrets are required for CI. The workflow uploads only the DMG and build verification records. The repository is public, so do not add private data or credentials.
