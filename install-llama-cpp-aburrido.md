## Install dependencies
```shell
$ sudo apt install -y build-essential cmake git libcurl4-openssl-dev pkg-config libssl-dev
```

## Descargar la ultima version de nvcc (NVIDIA CUDA Compiler)
```shell
$ wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2404/x86_64/cuda-keyring_1.1-1_all.deb
$ sudo dpkg -i cuda-keyring_1.1-1_all.deb
$ sudo apt update

$ sudo apt install -y cuda-toolkit

$ echo 'export PATH=/usr/local/cuda/bin:$PATH' >> ~/.bashrc
$ echo 'export LD_LIBRARY_PATH=/usr/local/cuda/lib64:$LD_LIBRARY_PATH' >> ~/.bashrc
$ source ~/.bashrc

# And check final nvcc version
$ nvcc --version
nvcc: NVIDIA (R) Cuda compiler driver
Copyright (c) 2005-2023 NVIDIA Corporation
Built on Fri_Jan__6_16:45:21_PST_2023
Cuda compilation tools, release 12.0, V12.0.140
Build cuda_12.0.r12.0/compiler.32267302_0
```

## Download master branch of llama.cpp sources to be comiled with RPC and CUDA enabled
```shell
$ git clone https://github.com/ggml-org/llama.cpp.git
```

## Compile llama.cpp for your NVIDIA Card

- Configure llama.cpp for compilaton on NVIDIA GeForce RTX 4060 with 32 VRAM
```shell
# If you must clean previous compilation before to start
$ rm -rf build

$ cmake -B build \
  -DGGML_CUDA=ON \
  -DGGML_RPC=ON \
  -DCMAKE_CUDA_ARCHITECTURES="120" \
  -DCMAKE_CUDA_COMPILER=/usr/local/cuda/bin/nvcc

cmake -B build \
  -DGGML_CUDA=ON \
  -DGGML_RPC=ON \
  -DCMAKE_CUDA_ARCHITECTURES="120" \
  -DCMAKE_CUDA_COMPILER=/usr/local/cuda/bin/nvcc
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
-- Found CUDAToolkit: /usr/local/cuda/targets/x86_64-linux/include (found version "13.5.79") 
-- CUDA Toolkit found
-- The CUDA compiler identification is NVIDIA 13.5.79
-- Detecting CUDA compiler ABI info
-- Detecting CUDA compiler ABI info - done
-- Check for working CUDA compiler: /usr/local/cuda/bin/nvcc - skipped
-- Detecting CUDA compile features
-- Detecting CUDA compile features - done
-- Using CMAKE_CUDA_ARCHITECTURES=89 CMAKE_CUDA_ARCHITECTURES_NATIVE=No CUDA devices found.-real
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
-- Configuring done (3.3s)
-- Generating done (0.2s)
-- Build files have been written to: /home/simur/git/llama.cpp/build  
```

- Compile llama.cpp
```shell
$ cmake --build build --config Release -j $(nproc)
```

- Check final llama compilation binaries
```shell
$ ls -la build/bin/llama-server build/bin/ggml-rpc-server
```

- Check llama compatible with RPC
```shell
$ ./build/bin/llama-server --help | grep -i rpc
```
## Check
Check conectivity between aburrido and ameno
```shell
nc -zv ameno.edv.uniovi.es 50052
Connection to ameno.edv.uniovi.es (156.35.152.62) 50052 port [tcp/*] succeeded!
```

Select a GGUF model and get the path
```shell
$ ollama ls
NAME                                                        ID              SIZE      MODIFIED     
qwen3.6:27b                                                 a50eda8ed977    17 GB     3 months ago    
nomic-embed-text:latest                                     0a109f422b47    274 MB    4 months ago    
hf.co/bartowski/Meta-Llama-3.1-8B-Instruct-GGUF:latest      c584bf675053    4.9 GB    5 months ago    
hf.co/Ralriki/multilingual-e5-large-instruct-GGUF:latest    562dcee28bed    406 MB    5 months ago    
hf.co/unsloth/Llama-3.2-3B-Instruct-GGUF:latest             3e1072e8b41c    2.0 GB    5 months ago    

$ ollama show --modelfile llama3.3:70b-instruct-q4_K_M | grep "^FROM "
FROM /usr/share/ollama/.ollama/models/blobs/sha256-4824460d29f2058aaf6e1118a63a7a197a09bed509f0e7d4e2efb1ee273b447d
```

Deploy the model selected 33% en AMENO y 67% en ABURRIDO:
```shell
./build/bin/llama-server \
  -m /usr/share/ollama/.ollama/models/blobs/sha256-4824460d29f2058aaf6e1118a63a7a197a09bed509f0e7d4e2efb1ee273b447d \
  --rpc ameno.edv.uniovi.es:50052 \
  -ngl 99 \
  -sm layer \
  -ts 0.33,0.67 \
  -c 8192 \
  -fa on \
  -ctk q8_0 -ctv q8_0 \
  --host 0.0.0.0 \
  --port 8081
 ```

Open ollama promt view:
```shell
http://aburrido.edv.uniovi.es:8081/
```