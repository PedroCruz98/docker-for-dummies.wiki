# Containers and Virtual Machines

### What are they?

Both **Virtual Machines** (VM) and **Containers** are software that allows us to create a “black box” where we can run applications. This gives us freedom to simulate different application environments or run isolated workloads.

Despite having a similar purpose, **Containers** and **VMs** differ in what they emulate. Broadly speaking, “[**VMs**] virtualize an entire machine down to the hardware layers and [**Containers**] only virtualize software layers above the operating system level” [2]. With that in mind, we can consider **VMs** as *heavyweight virtualizers* and **Containers** as *lightweight* ones.

**VMs** require more resources to set up, but they not only offer more flexibility in configuration and emulation—they are also considered more secure. **Containers**, on the other hand, are easier to set up but are less malleable and may be less secure, as they do not fully isolate themselves from the *host OS*.

### Which one to choose?

Despite being used for a similar purpose, **Containers** and **VMs** have different approaches:

- **Containers**: segregated applications/services on a host sharing the same operating system.
- **VMs**: isolated instances of an **OS** on a physical host that runs applications/services.

So, when it comes to choosing we have the following summary (*made by Google*):

| **Feature** | **Container** | **Virtual machine** |
| --- | --- | --- |
| **OS** | Shares the host operating system's kernel | Has its own kernel |
| **Portability** | More portable | Less portable |
| **Speed** | Faster to start up and shut down | Slower to start up and shut down |
| **Resource usage** | Uses fewer resources | Uses more resources |
| **Use cases** | Good for portable and scalable applications | Good for isolated applications |

### Where does Docker enter in this?

The company is currently investigating the feasibility of containerizing our product(s). This would help us to improve the overall reliability and predictability of the underlying infrastructure.

This is where **Docker** comes in — providing us a standard and efficient way to build, deploy, and run applications across different containerized environments.