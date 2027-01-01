# Intel macOS downstream maintenance

The default branch of this fork stores only the automation and its small downstream UI patch. It keeps unrelated upstream workflows inactive. The separate `master` branch remains a clean fast-forward mirror of the official source.

- Every six hours, the workflow checks the official `dsh-v*` tags and fast-forwards the fork's `master` branch when it can do so safely.
- A new official tag is checked out by its exact tag, then the patch in `patches/0001-readable-build-version.patch` is applied. Patch conflicts stop the build for review.
- GitHub-hosted `macos-26-intel` builds and verifies an x86_64 unsigned DMG. A separate job publishes the verified DMG and checksum as a release under the same `dsh-v*` tag.
- The workflow can also be started manually with an upstream tag.

The artifact is not signed with a Developer ID and is not notarized because this fork has no Apple signing credentials. Users may need to approve opening it in macOS. The build has no configured in-app update feed, so later versions must be downloaded and installed from the release page.

To provide signed, notarized installers and in-app updates, add a protected signing and notarization stage plus a public HTTPS update feed. Keep Apple credentials out of the job that checks out and runs upstream source.
