If you want to try out SPIR-V support in clover, you first need the following dependencies:
* [SPIRV-Tools](https://github.com/KhronosGroup/SPIRV-Tools);
* LLVM >= 5.0;
* [llvm-spirv](https://github.com/pierremoreau/llvm-spirv), branch “integrate_with_mesa”;
* [Mesa](https://github.com/pierremoreau/mesa/), branch “nouveau_spirv_support”.

Note: all the following steps are grouped in a Bash script named “build.sh” which can be found [here](https://gist.github.com/pierremoreau/5b8f830859d3c9c848358e62acffd0da), along with a “config.sh” file which configures where each package should be cloned, built and installed; do not forget to configure it!

## Clone and build SPIRV-Tools

```bash
git clone https://github.com/KhronosGroup/SPIRV-Tools ${SPIRVTOOLS_ROOT}
git clone https://github.com/KhronosGroup/SPIRV-Headers.git ${SPIRVTOOLS_ROOT}/external/spirv-headers
mkdir ${SPIRVTOOLS_BUILD} ${SPIRVTOOLS_INSTALL_PREFIX}
cd ${SPIRVTOOLS_BUILD}
cmake -GNinja -DCMAKE_INSTALL_PREFIX="${SPIRVTOOLS_INSTALL_PREFIX}" -DCMAKE_BUILD_TYPE=Release -DSPIRV_BUILD_COMPRESSION=ON ${SPIRVTOOLS_ROOT}
ninja install
```


## Clone and build llvm-spirv

```bash
git clone -b integrate_with_mesa https://github.com/pierremoreau/llvm-spirv ${LLVMSPIRV_ROOT}
mkdir ${LLVMSPIRV_BUILD} ${LLVMSPIRV_INSTALL_PREFIX}
cd ${LLVMSPIRV_BUILD}
cmake -GNinja -DCMAKE_INSTALL_PREFIX="${LLVMSPIRV_INSTALL_PREFIX}" ${LLVMSPIRV_ROOT}
ninja install
```


## Clone and build Mesa

```bash
git clone -b nouveau_spirv_support https://github.com/pierremoreau/mesa ${MESA_ROOT}
PKG_CONFIG_PATH="${LLVMSPIRV_INSTALL_PREFIX}/lib/pkgconfig:${SPIRVTOOLS_INSTALL_PREFIX}/lib64/pkgconfig" meson ${MESA_ROOT} ${MESA_BUILD}
# Work around meson not re-running and picking the new options when installing.
timeout 1s ninja -C ${MESA_BUILD}
# Besides the `gallium-opencl` and `prefix` options, you can customise the other ones as needed
PKG_CONFIG_PATH="${LLVMSPIRV_INSTALL_PREFIX}/lib/pkgconfig:${SPIRVTOOLS_INSTALL_PREFIX}/lib64/pkgconfig" meson configure "${MESA_BUILD}" -Dprefix="${MESA_INSTALL_PREFIX}" -Ddri-drivers="" -Dgallium-drivers=nouveau -Dgallium-opencl='icd' -Dgles1=False -Dgles2=False
meson configure ${MESA_BUILD}
mkdir ${MESA_INSTALL_PREFIX}
cd ${MESA_BUILD}
PKG_CONFIG_PATH="${LLVMSPIRV_INSTALL_PREFIX}/lib/pkgconfig:${SPIRVTOOLS_INSTALL_PREFIX}/lib64/pkgconfig" ninja install
ls /etc/OpenCL/vendors
# if there is no “mesa.icd” listed by the previous command, run the following command
#sudo ln -s ${MESA_INSTALL_PREFIX}/etc/OpenCL/vendors/mesa.icd /etc/OpenCL/vendors/mesa.icd
```


## Use the support

Create an environment file with the following content:
```bash
echo "#!/bin/bash

PATH=\"${LLVMSPIRV_INSTALL_PREFIX}/bin${PATH:+:${PATH}}\"
LD_LIBRARY_PATH=\"${SPIRVTOOLS_INSTALL_PREFIX}/lib64:${LLVMSPIRV_INSTALL_PREFIX}/lib:${MESA_INSTALL_PREFIX}/lib${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}\"

export PATH LD_LIBRARY_PATH" > ../mesa-spirvenv.sh
```

Before running existing OpenCL applications, source the environment file you just created (using the `source` command).

To compile an OpenCL C file to SPIR-V, you will need to first source the environment file from before and then run the following commands:
```bash
clang++ -emit-llvm -target spir64-unknown-unknown -cl-std=CL1.1 -include opencl-c.h -o your_file.bc -c your_file.cl
llvm-spirv -o your_file.spv your_file.bc
```
Replace “your_file” by the name of you OpenCL C file, and replace “spir64-unknown-unknown” by “spir-unknown-unknown” if your GPU is from the Tesla family; to know if your card is from the Tesla family, look at the [Nouveau wiki](https://nouveau.freedesktop.org/wiki/CodeNames/#NV50).