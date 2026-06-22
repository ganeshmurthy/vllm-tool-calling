# Llama 3.2 3B Overlays

This directory contains Kustomize overlays for the Llama 3.2 3B model that provide alternative resource configurations.

## Available Overlays

### cpu-high-memory

High memory configuration optimized for production workloads with larger batch sizes or longer context windows.

**Resources:**
- CPU limits: 8
- CPU requests: 4
- Memory limits: 52Gi
- Memory requests: 48Gi

**Use case:** Production environments with sufficient cluster capacity where you need better performance and can handle larger workloads.

**Deploy:**
```bash
oc apply -k vllm-tool-calling/llama3.2-3b/overlays/cpu-high-memory
```

## Base Configuration

The base CPU configuration is available at `../cpu/` with:
- CPU limits: 8
- CPU requests: 8
- Memory limits: 16Gi
- Memory requests: 16Gi

**Deploy:**
```bash
oc apply -k vllm-tool-calling/llama3.2-3b/cpu
```

## Creating Custom Overlays

You can create your own overlay by:

1. Creating a new directory (e.g., `cpu-custom/`)
2. Adding a `kustomization.yaml` that references `../../cpu`
3. Adding a `resources-patch.yaml` with your desired resources
4. Contributing it back to this repository

See the `cpu-high-memory` overlay as an example.
