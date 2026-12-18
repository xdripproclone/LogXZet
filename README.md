# LogXZet

Android logcat capture utility for collecting application, system, and crash logs.

## Requirements
- Android 8.0 (API 26) or newer
- Shizuku installed and running
- Shizuku permission granted to LogXZet

## Build
The GitHub Actions workflow in `.github/workflows/build.yml` can build the Android project and publish the APK as a workflow artifact.

## Security
Do not commit signing keystores, passwords, access tokens, or other secrets. Configure release signing through GitHub Actions secrets when required.

## Project status
Builds should be verified in GitHub Actions before distributing a release APK.
