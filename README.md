# Description
Uniovi Simur NVIDIA Cluster with llama.cpp RCP engine

## Hardware

| Node | NVIDIA Card | VRAM | CUDA Cores | Memory Interface | Bus Type | Maximum PCIe Link Speed | Graphics Clock | Memory Transfer Rate |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AMENO | NVIDIA GeForce RTX 4060 Ti | 16 GB | 4352 | 128-bit | PCI Express x8 Gen3 | 8,0 GT/s | 210 MHz | 810 MHz |
| ABURRIDO | NVIDIA GeForce RTX 5090 | 32 GB | 21760 | 512-bit | PCI Express x16 Gen5 | 32,0 GT/s | 195 MHz | 810 MHz |

## Steps

- [AMENO llama.cpp](./install-llama-cpp-ameno.md)
- [ABURRIDO llama.cpp](./install-llama-cpp-aburrido.md)

## Check
After open de server in AMENO and ABURRIDO GPU nodes and load the model [llama3.3:70b-instruct-q4_K_M](https://ollama.com/library/llama3.3:70b-instruct-q4_K_M):New state of the art 70B model. Llama 3.3 70B offers similar performance compared to the Llama 3.1 405B model.

Check the distribution of the model's layers between GPU nodes: 33% for AMENO and 67% for ABURRIDO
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