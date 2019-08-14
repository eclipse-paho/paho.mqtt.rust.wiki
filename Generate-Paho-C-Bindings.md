# Generate Paho C Bindings

The Paho MQTT Rust client wraps the Paho C library which handles network interactions. The Rust repository contains a Git submodule normally pointing to the the latest stable C library source release on GitHub. The Rust _paho-mqtt-sys_ crate can automatically build the C library and use the rather amazing `bindgen` crate to automatically generate the bindings to the C library.

The problem with using `bindgen` inside the build is that it has a _lot_ of dependencies and really slows down compilation of any application that includes the Paho Rust crate. This is especially true when building natively on a small embedded target like an ARM board. It can take 10, 20, 30 minutes or more depending on the board.

This is especially problematic since the binding will never change, unless we update the version of Paho C. Therefore we can create the bindings for a version of the C library once, store it in the repository, and reuse it to speed up the build.

The one minor issue id that there _could_ be differences in the bindings for different target platforms. The ones included in the Paho Rust repository were generated on an x86_64 running a recent version of Mint/Ubuntu Linux. They appear to work on ARM v7 and v8 boards, but there is no guarantee. So it might be wise for users to regenerate the bindings for their targets.

The methods described here can be used to generate target-specific bindings, or to upgrade for a new version of the Paho C library.