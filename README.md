# Description
Uniovi Simur NVIDIA Cluster with llama.cpp RCP engine

## Arcbhitecture
```mermaid
flowchart LR
    subgraph Cliente["Cliente / Usuario"]
        U["Navegador / curl / App<br/>(API OpenAI compatible)"]
    end

    subgraph Aburrido["Nodo Coordinador: aburrido<br/>(RTX 5090 — 32 GB VRAM · CUDA 13.5)"]
        S["llama-server<br/>(:8081 HTTP/API)"]
        M["Modelo GGUF en disco<br/>(~40 GB · 70B Q4_K_M)"]
        G1["CUDA0 (Local)<br/>~67% de las capas<br/>(~29.3 GiB VRAM)"]
        M --> S
        S --> G1
    end

    subgraph Ameno["Nodo Worker RPC: ameno<br/>(RTX 4060 Ti — 16 GB VRAM · CUDA 12.8)"]
        R1["ggml-rpc-server<br/>(:50052 TCP)"]
        G2["RPC0 (Remoto)<br/>~33% de las capas<br/>(~14.0 GiB VRAM)"]
        R1 --> G2
    end

    subgraph Extra["Nodo Worker Opcional: nodo_3<br/>(GPU adicional)"]
        R2["ggml-rpc-server<br/>(:50052 TCP)"]
        G3["RPC1 (Remoto)<br/>Fracción proporcional<br/>según su VRAM"]
        R2 --> G3
    end

    U -- "HTTP / JSON (:8081)" --> S
    S <-- "RPC / TCP (:50052)<br/>Pesos al cargar + Activaciones" --> R1
    S <-. "RPC / TCP (:50052)<br/>(si añades un 3er nodo)" .-> R2
```

## Hardware

| Node | NVIDIA Card | VRAM | CUDA Cores | Memory Interface | Bus Type | Maximum PCIe Link Speed | Graphics Clock | Memory Transfer Rate |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AMENO | NVIDIA GeForce RTX 4060 Ti | 16 GB | 4352 | 128-bit | PCI Express x8 Gen3 | 8,0 GT/s | 210 MHz | 810 MHz |
| ABURRIDO | NVIDIA GeForce RTX 5090 | 32 GB | 21760 | 512-bit | PCI Express x16 Gen5 | 32,0 GT/s | 195 MHz | 810 MHz |
| GPU NODE | NVIDIA GeForce RTX ? | ? GB | ? | ?-bit | PCI Express ? | ? GT/s | ? MHz | ? MHz |

## Steps

- [AMENO llama.cpp](./install-llama-cpp-ameno.md)
- [ABURRIDO llama.cpp](./install-llama-cpp-aburrido.md)

## Check connection in the cluster
We can check the connectivity between coordinator GPU node (ABURRIDO) and the rest of the GPU nodes (AMENO) in the cluster:
```shell
nc -zv ameno.edv.uniovi.es 50052
Connection to ameno.edv.uniovi.es (156.35.152.62) 50052 port [tcp/*] succeeded!
```

## Start a LLM model
To deploy a LLM model in cluster we must start a RPC server in each GPU working node and start our model from the coordinator GPU node:

- Inside AMENO (working GPU node) stat the RPC server for 50052 port open to any request, start RPC Server:
```shell 
./build/bin/ggml-rpc-server -H 0.0.0.0 -p 50052
ggml_cuda_init: failed to initialize CUDA: CUDA driver version is insufficient for CUDA runtime version

!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
WARNING: Host ('0.0.0.0') is != '127.0.0.1'
         Never expose the RPC server to an open network!
         This is an experimental feature and is not secure!
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!

Starting RPC server v12.0.0
  endpoint       : 0.0.0.0:50052
  local cache    : n/a
Devices:
  CPU: Intel(R) Core(TM) i9-10900X CPU @ 3.70GHz (31770 MiB, 31770 MiB free)
  transport      : TCP
Accepted client connection
recv returned 0 (peer closed?)
Client connection closed
```

- Inside ABURRIDO (coordinator GPU node): deployte the LM model. Select a GGUF model and get the path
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

### `llama-server` Parameter Breakdown

* **`./build/bin/llama-server`**  
  The compiled `llama.cpp` HTTP server binary that loads the model, coordinates inference across the cluster, and exposes a web UI and an OpenAI-compatible REST API.

* **`-m /usr/share/ollama/.ollama/models/blobs/sha256-4824460d29f2058aaf6e1118a63a7a197a09bed509f0e7d4e2efb1ee273b447d`**  
  (`--model`) Path to the GGUF model file on disk. In this case, it points directly to the model blob downloaded by Ollama (~40 GB for the 70B `Q4_K_M` model).

* **`--rpc ameno.edv.uniovi.es:50052`**  
  Connects to the remote `ggml-rpc-server` running on `ameno` over TCP port `50052`, exposing its GPU (RTX 4060 Ti, 16 GB) as an additional compute device (`RPC0`) alongside the local GPU (RTX 5090, 32 GB).

* **`-ngl 99`**  
  (`--n-gpu-layers`) Number of transformer layers to offload to GPU memory. Setting `99` ensures that all layers of the model are offloaded to the GPUs rather than left on system RAM/CPU.

* **`-sm layer`**  
  (`--split-mode layer`) Defines how the model is split across multiple GPUs. In `layer` mode, consecutive transformer layers are assigned to different GPUs and executed sequentially, which minimizes network traffic over RPC compared to row splitting.

* **`-ts 0.33,0.67`**  
  (`--tensor-split`) Controls the proportion of the model placed on each GPU. In your setup, it assigns roughly **33%** of the layers to `ameno` (RTX 4060 Ti, 16 GB) and **67%** to `aburrido` (RTX 5090, 32 GB), matching their 1:2 VRAM ratio.

* **`-c 8192`**  
  (`--ctx-size`) Sets the context window size in tokens (8,192 tokens) available for prompts and generated responses. Larger values consume more VRAM for the KV cache.

* **`-fa on`**  
  (`--flash-attn`) Enables Flash Attention, an optimization that reduces KV cache memory usage and speeds up attention computation, especially on longer contexts.

* **`-ctk q8_0 -ctv q8_0`**  
  (`--cache-type-k` and `--cache-type-v`) Quantizes the Key (`K`) and Value (`V`) attention cache to 8-bit (`q8_0`) instead of 16-bit (`f16`). This roughly halves the VRAM required by the context window with minimal impact on output quality.

* **`--host 0.0.0.0`**  
  Binds the HTTP server to all network interfaces on `aburrido`, allowing other machines on the network (not just `localhost`) to access the

Open ollama promt view:
```shell
http://aburrido.edv.uniovi.es:8081/
```

## Check a LLM model
After deployed the model shared by all cluster GPU nodes: AMENO and ABURRIDO the model [llama3.3:70b-instruct-q4_K_M](https://ollama.com/library/llama3.3:70b-instruct-q4_K_M):New state of the art 70B model. Llama 3.3 70B offers similar performance compared to the Llama 3.1 405B model.

We can check the distribution of the model's layers between GPU nodes: 33% for AMENO and 67% for ABURRIDO
```shell
$ nvidia-smi --query-gpu=name,memory.used,memory.total,utilization.gpu --format=csv
name, memory.used [MiB], memory.total [MiB], utilization.gpu [%]
NVIDIA GeForce RTX 4060 Ti, 14381 MiB, 16380 MiB, 77 %

$ nvidia-smi --query-gpu=name,memory.used,memory.total,utilization.gpu --format=csv
name, memory.used [MiB], memory.total [MiB], utilization.gpu [%]
NVIDIA GeForce RTX 5090, 29955 MiB, 32607 MiB, 0 %
```

The split between the two GPUs has landed right on the 2:1 ratio:

AMENO (RTX 4060 Ti): 14381 MiB / 16380 MiB (~88% of VRAM, ~14.0 GiB used, leaving ~2 GiB of headroom).
ABURRIDO (RTX 5090): 29955 MiB / 32607 MiB (~92% of VRAM, ~29.3 GiB used, leaving ~2.6 GiB of headroom).
Combined total: ~43.3 GiB of VRAM in use across the two Linux nodes.

Why do you see 77% on ameno and 0% on aburrido?
This is completely normal in layer-wise distributed inference (-sm layer):

Processing is sequential: first the layers assigned to one GPU run, and then those of the other.
At the exact moment you took the screenshot, the RTX 4060 Ti (ameno) was executing its layers (or transferring activations), while the RTX 5090 (aburrido) had already finished its turn or was waiting for the next batch. Also, the 5090 computes much faster than the 4060 Ti, so it spends less time at 100% utilization.

To check in realtime the execution of a prompt execute this command in both GPU nodes and watch:
```shell
$ watch -n 0.3 nvidia-smi --query-gpu=memory.used,utilization.gpu,power.draw --format=csv
```

![NVIDIA RTX-4060 VRAM](./images/nvidia-4060-vram-model.png)
![NVIDIA RTX-5090 VRAM](./images/nvidia-5090-vram-model.png)


## Including more GPU nodes
If we want include more nodes we must recompile llama.cpp foir each NVIDIA card as usual and deploy the LLM model including all GPU nodes like this:
```shell
./build/bin/llama-server \
  -m /usr/share/ollama/.ollama/models/blobs/sha256-4824460d29f2058aaf6e1118a63a7a197a09bed509f0e7d4e2efb1ee273b447d \
  --rpc ameno.edv.uniovi.es:50052,tercer_nodo.edv.uniovi.es:50052 \
  -ngl 99 \
  -sm layer \
  -ts 0.25,0.25,0.50 \
  -c 8192 \
  -fa on \
  -ctk q8_0 -ctv q8_0 \
  --host 0.0.0.0 \
  --port 8081
```