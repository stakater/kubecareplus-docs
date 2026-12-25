# Updating Clusters

`Version: 25 Dec 2026`

A Kubernetes cluster and its components are constantly evolving, with functional and security issues being detected and fixed during operation. New features emerge regularly. Keeping the clusters in the Order on a supported version is part of the Service.

## Types of Updates

The following update types are available:

* Major-release is a planned update of cluster components that involves making backwards-incompatible API changes. Releases result in incrementing the major version (`X`) component in the semantic version number (`X.Y.Z`).

* Minor-release is a planned update of cluster components that involves a feature extension or change. Releases result in incrementing the minor version (`Y`) component in the semantic version number (`X.Y.Z`).

* Patch-release is an unplanned update of cluster components to fix errors or other functional issues that have already led or may lead to instability of the cluster. Patch-releases result in incrementing the patch version (`Z`) component in the semantic version number (`X.Y.Z`).

## Change Windows

Planned updates are agreed with the Customer in advance and carried out in a change window. Stakater applies a planned update to non-production clusters before production clusters, so that the Customer can observe the result before it reaches production.

The available options for configuring update windows for the cluster are:

Type of update | Update time | Standard | Premium
--- | --- | --- | ---
Major- or Minor-release | Regular business hours | Selecting a time window for updates is possible | Selecting a time window for updates is possible
Major- or Minor-release | Non-business hours | For an additional fee | Included
Patch-release | Regular business hours | Selecting a time window for updates isn't possible | Selecting a time window for updates is possible
Patch-release | Non-business hours | For an additional fee | Included

Where a planned update requires a Stakater engineer to act on the cluster directly, access is granted by the Customer for the duration of the change window and withdrawn when the window closes, as described in [Technical Support](./technical-support.md).

A rollback plan is agreed with the Customer before a Major- or Minor-release update begins.
