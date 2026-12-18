## Install dependencies
```shell
$ sudo apt update
$ sudo dpkg --configure -a
$ sudo apt --fix-broken install -y
$ sudo apt install -y build-essential cmake git libcurl4-openssl-dev pkg-config libssl-dev
```

## Download the nvcc (NVIDIA CUDA Compiler) including RPC and compatible with your NVIDIA drivers
```shell
$ sudo apt install -y cuda-toolkit-12-8

$ export PATH=/usr/local/cuda-12.8/bin:$PATH
$ export LD_LIBRARY_PATH=/usr/local/cuda-12.8/lib64:$LD_LIBRARY_PATH
$ source ~/.bashrc

# And check final nvcc version
$ nvcc --version
nvcc: NVIDIA (R) Cuda compiler driver
Copyright (c) 2005-2025 NVIDIA Corporation
Built on Fri_Feb_21_20:23:50_PST_2025
Cuda compilation tools, release 12.8, V12.8.93
Build cuda_12.8.r12.8/compiler.35583870_0
```

## Download master branch of llama.cpp sources to be comiled with RPC and CUDA enabled
```shell
$ git clone https://github.com/ggml-org/llama.cpp.git
```

## Compile llama.cpp for your NVIDIA Card

- Configure llama.cpp for compilation on NVIDIA GeForce RTX 4060 with 16 VRAM and each GPU nodes included in the cluster:
```shell
# If you must clean previous compilation before start
$ rm -rf build
```

```shell
# configure llama.cpp for compilation. Define the NVIDIA compiler nvcc explicity and architecture for your NVIDIA card
$ cmake -B build \
  -DGGML_CUDA=ON \
  -DGGML_RPC=ON \
  -DCMAKE_CUDA_ARCHITECTURES="89" \
  -DCMAKE_CUDA_COMPILER=/usr/local/cuda-12.8/bin/nvcc

-- The C compiler identification is GNU 13.3.0
-- The CXX compiler identification is GNU 13.3.0
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Check for working C compiler: /usr/bin/cc - skipped
-- Detecting C compile features
-- Detecting C compile features - done
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Check for working CXX compiler: /usr/bin/c++ - skipped
-- Detecting CXX compile features
-- Detecting CXX compile features - done
-- llama.cpp version: 1.2.0-dev
CMAKE_BUILD_TYPE=Release
-- Found Git: /usr/bin/git (found version "2.43.0") 
-- The ASM compiler identification is GNU
-- Found assembler: /usr/bin/cc
-- Performing Test CMAKE_HAVE_LIBC_PTHREAD
-- Performing Test CMAKE_HAVE_LIBC_PTHREAD - Success
-- Found Threads: TRUE  
-- Warning: ccache not found - consider installing it for faster compilation or disable this warning with GGML_CCACHE=OFF
-- CMAKE_SYSTEM_PROCESSOR: x86_64
-- GGML_SYSTEM_ARCH: x86
-- Found OpenMP_C: -fopenmp (found version "4.5") 
-- Found OpenMP_CXX: -fopenmp (found version "4.5") 
-- Found OpenMP: TRUE (found version "4.5")  
-- Including CPU backend
-- x86 detected
-- Adding CPU backend variant ggml-cpu: -march=native 
-- Found CUDAToolkit: /usr/local/cuda-12.8/targets/x86_64-linux/include (found version "12.8.93") 
-- CUDA Toolkit found
-- The CUDA compiler identification is NVIDIA 12.8.93
-- Detecting CUDA compiler ABI info
-- Detecting CUDA compiler ABI info - done
-- Check for working CUDA compiler: /usr/local/cuda-12.8/bin/nvcc - skipped
-- Detecting CUDA compile features
-- Detecting CUDA compile features - done
-- Using CMAKE_CUDA_ARCHITECTURES=89 CMAKE_CUDA_ARCHITECTURES_NATIVE=89-real
-- FlashAttention K-V type combinations: f16-f16;q4_0-q4_0;q8_0-q8_0;bf16-bf16;f8_e4m3-f8_e4m3
-- Could NOT find NCCL (missing: NCCL_LIBRARY NCCL_INCLUDE_DIR) 
-- Warning: NCCL not found, performance for multiple CUDA GPUs will be suboptimal
-- CUDA host compiler is GNU 12.3.0
-- Including CUDA backend
-- Using RPC backend
--   RDMA transport disabled
-- Including RPC backend
-- ggml version: 1.3.0
-- ggml commit:  2d69dd657
-- Found OpenSSL: /usr/lib/x86_64-linux-gnu/libcrypto.so (found version "3.0.13")  
-- Performing Test OPENSSL_VERSION_SUPPORTED
-- Performing Test OPENSSL_VERSION_SUPPORTED - Success
-- OpenSSL found: 3.0.13
-- Generating embedded license file for target: llama-app
-- Configuring done (3.4s)
-- Generating done (0.2s)
-- Build files have been written to: /home/simur/git/llama.cpp/build
```

- Compile llama.cpp for working GPU nodes defining the target `ggml-rpc-server` (only the RPC server)
```shell
$ cmake --build build --config Release --target ggml-rpc-server -j $(nproc)
```

- Check final llama.cpp compilation binary, called `ggml-rpc-server`
```shell
$ ./build/bin/ggml-rpc-server --help
ggml_cuda_init: found 1 CUDA devices (Total VRAM: 15956 MiB):
  Device 0: NVIDIA GeForce RTX 4060 Ti, compute capability 8.9, VMM: yes, VRAM: 15956 MiB
Usage: ./build/bin/ggml-rpc-server [options]

options:
  -h, --help                       show this help message and exit
  -t, --threads N                  number of threads for the CPU device (default: 10)
  -d, --device <dev1,dev2,...>     comma-separated list of devices
  -H, --host HOST                  host to bind to (default: 127.0.0.1)
  -p, --port PORT                  port to bind to (default: 50052)
  -c, --cache                      enable local file cache
```

- Open firewall ports if you have any firewall activated:
```shell 
$ sudo ufw allow 50052/tcp
Reglas actualizadas
Reglas actualizadas (v6)
```