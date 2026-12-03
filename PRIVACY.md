# Privacy Policy — Corelight Bundle Builder

_Last updated: December 3, 2026_

Corelight Bundle Builder runs entirely on your own computer. It does not collect, track, or send any personal data or usage data to the developer or to any third party. There are no analytics, no telemetry, no advertising, and no accounts.

## What the app connects to

The app only makes network connections that you ask for:

- **Git repositories you enter.** To build a bundle, the app downloads the package repositories at the URLs you type or load from an existing bundle (for example on GitHub or GitLab).
- **Your own Fleet Manager (optional).** If you choose to upload a bundle, the app connects to the Fleet Manager address you enter, using the username and password you provide.

## Credentials

- A **Git personal access token** you enter is sent only to the git host you're cloning from, to authenticate that download.
- **Fleet Manager credentials** you enter are sent only to that Fleet Manager.

Neither is saved to disk or sent anywhere else. Both are discarded when you close the app.

## Data stored on your computer

Bundles you build, and bundle files you load to extend, are kept in the app's local data folder on your computer so you can download them. They never leave your computer unless you choose to upload a bundle to your own Fleet Manager. You can delete this folder at any time.

## Contact

Questions about this policy: open an issue at https://github.com/zeekallab/CorelightBundleBuilder/issues
