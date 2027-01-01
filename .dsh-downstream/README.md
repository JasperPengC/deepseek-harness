# Intel macOS downstream maintenance

The default branch of this fork stores the automation and three downstream patches. It keeps unrelated upstream workflows inactive. The separate `master` branch remains a clean fast-forward mirror of the official source.

- Every six hours, the workflow checks the official `dsh-v*` tags and fast-forwards the fork's `master` branch when it can do so safely.
- A new official tag is checked out by its exact tag, then `0001-readable-build-version.patch`, the base64-encoded `0002-sparkle-intel-updates.patch.b64`, and `0003-sparkle-channel-smoke-validation.patch` are applied in order. The workflow decodes the pinned `electron-sparkle-updater@0.5.3` pnpm patch before the frozen install. Patch conflicts stop the build for review.
- The validation overlay gives packaged Office smoke extra cold-start time and selects the Sparkle appcast matching the configured update channel.
- GitHub-hosted `macos-26-intel` builds and verifies an x86_64 unsigned DMG and Sparkle update ZIP. It also confirms the Sparkle public key and HTTPS feed URL are embedded in both packaged app copies. The appcast carries an Ed25519 signature for the update ZIP.
- A workflow dispatch from a feature branch is validation-only. It uses a temporary Ed25519 key, generates a validation appcast, uploads checked files as a short-lived Actions artifact, and skips the upstream mirror push, tag push, and GitHub Release publication.
- Default-branch release automation requires the `SPARKLE_ED_PUBLIC_KEY` repository variable, `SPARKLE_ED_PRIVATE_KEY` Actions secret, and `DSH_SPARKLE_FEED_BASE_URL` repository variable. The public key is available to the Intel build job. The private key is read only by the separate publication job, kept in runner temporary storage, and checked against the configured public key before signing. Store the private key as the base64 text exported by Sparkle `generate_keys`. No production key has been configured yet.
- The version Release contains the DMG, update ZIP, and checksums. The fixed `sparkle-feed` prerelease contains the public `appcast-stable.xml` or `appcast-nightly.xml` asset and does not become GitHub's latest application Release.
- The workflow can also be started manually with an upstream tag.

The app is not signed with a Developer ID and is not notarized because this fork has no Apple signing credentials. Users may need to approve opening it in macOS. Sparkle Ed25519 authenticates update ZIP contents, but does not replace Developer ID signing or notarization.

The feature-branch appcast uses the reserved `updates.example.invalid` hostname and is only for CI inspection. It is not a usable update endpoint. Before enabling default-branch releases, set `DSH_SPARKLE_FEED_BASE_URL` to `https://github.com/<owner>/<repo>/releases/download/sparkle-feed` and configure the matching key variable and secret. Apple credentials are not required for the Ed25519 update-archive signature.
