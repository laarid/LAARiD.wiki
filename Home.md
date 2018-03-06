Welcome to the LAARiD wiki!

## Porting Sequence
### New Debian testing release
1. Create new suite section for bintray: build [laarid-bintray-dist-creator](https://github.com/laarid/package_laarid-bintray-dist-creator)
2. Build [native-build](https://github.com/laarid/docker_native-build) docker images. [![Build Status](https://travis-ci.org/laarid/docker_native-build.svg?branch=buster)](https://travis-ci.org/laarid/docker_native-build)
3. Build [cross-build](https://github.com/laarid/docker_cross-build) docker images. [![Build Status](https://travis-ci.org/laarid/docker_cross-build.svg?branch=buster)](https://travis-ci.org/laarid/docker_cross-build)
4. Build packages:
    * [debian-mako](https://github.com/laarid/package_debian-mako) [![Build Status](https://travis-ci.org/laarid/package_debian-mako.svg?branch=buster)](https://travis-ci.org/laarid/package_debian-mako)
    * [debian-vulkan](https://github.com/laarid/package_debian-vulkan) [![Build Status](https://travis-ci.org/laarid/package_debian-vulkan.svg?branch=buster)](https://travis-ci.org/laarid/package_debian-vulkan)
    * [android-bionic](https://github.com/laarid/package_android-bionic) [![Build Status](https://travis-ci.org/laarid/package_android-bionic.svg?branch=buster)](https://travis-ci.org/laarid/package_android-bionic)
    * [android-libunwind](https://github.com/laarid/package_android-libunwind) [![Build Status](https://travis-ci.org/laarid/package_android-libunwind.svg?branch=buster)](https://travis-ci.org/laarid/package_android-libunwind)
5. Build packages:
    * [android-system-core](https://github.com/laarid/package_android-system-core) (stage 1) [![Build Status](https://travis-ci.org/laarid/package_android-system-core.svg?branch=buster)](https://travis-ci.org/laarid/package_android-system-core)
6. Build packages:
    * [android-system-extras](https://github.com/laarid/package_android-system-extras) [![Build Status](https://travis-ci.org/laarid/package_android-system-extras.svg?branch=buster)](https://travis-ci.org/laarid/package_android-system-extras)
    * [android-libhardware](https://github.com/laarid/package_android-libhardware) [![Build Status](https://travis-ci.org/laarid/package_android-libhardware.svg?branch=buster)](https://travis-ci.org/laarid/package_android-libhardware)
    * [android-libhardware-legacy](https://github.com/laarid/package_android-libhardware-legacy) [![Build Status](https://travis-ci.org/laarid/package_android-libhardware-legacy.svg?branch=buster)](https://travis-ci.org/laarid/package_android-libhardware-legacy)
    * [android-libnativehelper](https://github.com/laarid/package_android-libnativehelper) [![Build Status](https://travis-ci.org/laarid/package_android-libnativehelper.svg?branch=buster)](https://travis-ci.org/laarid/package_android-libnativehelper)
7. Build packages:
    * [android-drm-gralloc](https://github.com/laarid/package_android-drm-gralloc) (stage 1) [![Build Status](https://travis-ci.org/laarid/package_android-drm-gralloc.svg?branch=buster)](https://travis-ci.org/laarid/package_android-drm-gralloc)
    * [android-system-core](https://github.com/laarid/package_android-system-core) (stage 2) [![Build Status](https://travis-ci.org/laarid/package_android-system-core.svg?branch=buster)](https://travis-ci.org/laarid/package_android-system-core)
8. Build packages:
    * [android-frameworks-native](https://github.com/laarid/package_android-frameworks-native) (stage 1) [![Build Status](https://travis-ci.org/laarid/package_android-frameworks-native.svg?branch=buster)](https://travis-ci.org/laarid/package_android-frameworks-native)
9. Build packages:
    * [debian-mesa](https://github.com/laarid/package_debian-mesa) [![Build Status](https://travis-ci.org/laarid/package_debian-mesa.svg?branch=buster)](https://travis-ci.org/laarid/package_debian-mesa)
10. Build packages:
    * [android-drm-gralloc](https://github.com/laarid/package_android-drm-gralloc) (stage 2) [![Build Status](https://travis-ci.org/laarid/package_android-drm-gralloc.svg?branch=buster)](https://travis-ci.org/laarid/package_android-drm-gralloc)
    * [android-frameworks-native](https://github.com/laarid/package_android-frameworks-native) (stage 2) [![Build Status](https://travis-ci.org/laarid/package_android-frameworks-native.svg?branch=buster)](https://travis-ci.org/laarid/package_android-frameworks-native)
11. Build packages:
    * [android-drm-hwcomposer](https://github.com/laarid/package_android-drm-hwcomposer) [![Build Status](https://travis-ci.org/laarid/package_android-drm-hwcomposer.svg?branch=buster)](https://travis-ci.org/laarid/package_android-drm-hwcomposer)
