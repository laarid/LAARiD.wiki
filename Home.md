Welcome to the LAARiD wiki!

## Porting Sequence
### New Debian testing release
1. Create new suite section for bintray: build [laarid-bintray-dist-creator](https://github.com/laarid/package_laarid-bintray-dist-creator)
2. Build [native-build](https://github.com/laarid/docker_native-build) docker images.
3. Build [cross-build](https://github.com/laarid/docker_cross-build) docker images.
4. Build stage 0 packages:
    * [debian-mako](https://github.com/laarid/package_debian-mako)
    * [debian-vulkan](https://github.com/laarid/package_debian-vulkan)
    * [android-bionic](https://github.com/laarid/package_android-bionic)
5. Build [android-system-core](https://github.com/laarid/package_android-system-core) stage 1 packages.