Welcome to the LAARiD wiki!

## Porting Sequence
### New Debian testing release
1. Create new suite section for bintray: build [laarid-bintray-dist-creator](https://github.com/laarid/package_laarid-bintray-dist-creator)
2. Build [native-build](https://github.com/laarid/docker_native-build) docker images.
3. Build [cross-build](https://github.com/laarid/docker_cross-build) docker images.
4. Build packages:
    * [debian-mako](https://github.com/laarid/package_debian-mako)
    * [debian-vulkan](https://github.com/laarid/package_debian-vulkan)
    * [android-bionic](https://github.com/laarid/package_android-bionic)
5. Build packages:
    * [android-system-core](https://github.com/laarid/package_android-system-core)(stage 1)
6. Build packages:
    * [android-libhardware](https://github.com/laarid/package_android-libhardware)
7. TBD:
    * [android-drm-gralloc](https://github.com/laarid/package_android-drm-gralloc)
    * [android-drm-hwcomposer](https://github.com/laarid/package_android-drm-hwcomposer)
    * [android-system-core](https://github.com/laarid/package_android-system-core)(stage 2)