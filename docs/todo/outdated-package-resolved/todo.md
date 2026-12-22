# Update Package.resolved

`swift build --build-tests` fails with the `Package.resolved` of the package, which pins older revisions of `snap-core` and `snap-foundation`. `StyleLabel.swift` reports that the generic parameter `Content` could not be inferred.

- The build succeeds after `swift package update`.
- Update the file and check whether the one of `SnapStyleDemo` needs an update as well.
