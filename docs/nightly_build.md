# Nightly builds

Google Play builds and Firebase App Distribution have been disabled. A F-Droid nightly APK can be built locally with:

```sh
./gradlew assembleFdroidNightly
```

The GitHub Actions nightly workflow builds the same F-Droid variant and stores the APK as a workflow artifact.
