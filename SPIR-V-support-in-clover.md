If you want to try out SPIR-V support in clover, you first need the following dependencies:
* [SPIRV-Tools](https://github.com/KhronosGroup/SPIRV-Tools);
* LLVM >= 5.0;
* [llvm-spirv](https://github.com/pierremoreau/llvm-spirv), branch “integrate_with_mesa”;
* [Mesa](https://github.com/pierremoreau/mesa/), branch “clover_spirv_series_v3”.


## Clone and build SPIRV-Tools

```bash
cd ${SPIRVTOOLS_ROOT}
git clone https://github.com/KhronosGroup/SPIRV-Tools
cd ${SPIRVTOOLS_BUILD}
cmake -GNinja -DCMAKE_INSTALL_PREFIX="${SPIRVTOOLS_INSTALL_PREFIX}" -DCMAKE_BUILD_TYPE=Release -DSPIRV_BUILD_COMPRESSION=ON  ${SPIRVTOOLS_ROOT}/SPIRV-Tools
ninja install
```


## Clone and build llvm-spirv

```bash
cd ${LLVMSPIRV_ROOT}
git clone -b integrate_with_mesa https://github.com/pierremoreau/llvm-spirv
cd ${LLVMSPIRV_BUILD}
cmake -GNinja -DCMAKE_INSTALL_PREFIX="${LLVMSPIRV_INSTALL_PREFIX}" -DSPIRV_USE_LLVM_API=OFF ${LLVMSPIRV_ROOT}/llvm-spirv
ninja install
```


## Clone and build Mesa

```bash
cd ${MESA_ROOT}
git clone -b clover_spirv_series_v3 https://github.com/pierremoreau/mesa
PKG_CONFIG_PATH="${LLVMSPIRV_INSTALL_PREFIX}/lib/pkgconfig:${SPIRVTOOLS_INSTALL_PREFIX}/lib64/pkgconfig" meson . ${MESA_BUILD}
cd ${MESA_BUILD}
# Besides the `gallium-opencl` and `prefix` options, you can customise the other ones as needed
PKG_CONFIG_PATH="${LLVMSPIRV_INSTALL_PREFIX}/lib/pkgconfig:${SPIRVTOOLS_INSTALL_PREFIX}/lib64/pkgconfig" meson configure . -Dprefix=${MESA_INSTALL_PREFIX} -Ddri-drivers="" -Dgallium-drivers=r600,radeon -Dgallium-opencl='icd' -Dgles1=False -Dgles2=False
ninja install
ls /etc/OpenCL/vendors
# if there is no “mesa.icd” listed by the previous command, run the following command
sudo ln -s ${MESA_INSTALL_PREFIX}/etc/OpenCL/vendors/mesa.icd /etc/OpenCL/vendors/mesa.icd
```


## Use the support

Create a environment file with the following content:
```bash
echo "#!/bin/bash

PATH="${LLVMSPIRV_INSTALL_PREFIX}/bin${PATH:-:${PATH}}"
LD_LIBRARY_PATH="${SPIRVTOOLS_INSTALL_PREFIX}/lib64:${LLVMSPIRV_INSTALL_PREFIX}:${MESA_INSTALL_PREFIX}${LD_LIBRARY_PATH:-:${LD_LIBRARY_PATH}}

export PATH LD_LIBRARY_PATH
" > mesa-spirvenv.sh
```

Before running existing OpenCL applications, source the environment file you just created (using the `source` command), and set the environment variable `CLOVER_USE_SPIRV=1` to use the new SPIR-V path.