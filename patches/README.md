# HyperOS Android 17 test build

Based on Shizuku v13.6.0 (2650830c). The pinned Shizuku-API submodule is unchanged; apply the compatibility patch before building:

```sh
git submodule update --init --recursive
git -C api apply --check ../patches/hyperos-android17-user-service.patch
git -C api apply ../patches/hyperos-android17-user-service.patch
./gradlew :manager:assembleRelease
```

The branch workflow performs these steps automatically and uploads a test APK. With no local signing properties, the upstream build defaults to debug signing, which is incompatible with an installed official APK. This is an experimental workaround for a null process name during UserService initialization on HyperOS Android 17. Device validation is required. It does not change Shizuku authorization checks or Linux process privileges.
