# Customizing CPU and Memory Resources with Kustomize Overlays

This guide explains how to override the default CPU and memory resource configurations for vLLM model deployments using Kustomize overlays.

## Default Resources

All CPU models in this repository use the following default resource settings:
- **CPU limits**: `6`
- **CPU requests**: `4`
- **Memory limits**: `24Gi`
- **Memory requests**: `16Gi`

## Creating a Custom Overlay

### Step 1: Create Your Overlay Directory

Create a new directory for your custom configuration:
```bash
mkdir -p my-custom-deployment
cd my-custom-deployment
```

### Step 2: Create kustomization.yaml

Create a `kustomization.yaml` file that references the base configuration and applies your patch:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

# Reference the base configuration from the vllm-tool-calling repository
resources:
  - /path/to/vllm-tool-calling/granite3.2-8b/cpu

# Apply custom resource patches
patches:
  - path: resources-patch.yaml
    target:
      kind: InferenceService
      name: granite32-8b-cpu
```

**Note**: Update the `resources` path to point to your model and device:
- For granite3.2-8b CPU: `vllm-tool-calling/granite3.2-8b/cpu`
- For llama3.2-1b CPU: `vllm-tool-calling/llama3.2-1b/cpu`
- For llama3.2-3b CPU: `vllm-tool-calling/llama3.2-3b/cpu`

And update the `name` in the target to match:
- `granite32-8b-cpu`
- `llama32-1b-cpu`
- `llama32-3b-cpu`

### Step 3: Create resources-patch.yaml

Create a `resources-patch.yaml` file with your desired CPU and memory values:

```yaml
apiVersion: serving.kserve.io/v1beta1
kind: InferenceService
metadata:
  name: granite32-8b-cpu
spec:
  predictor:
    model:
      resources:
        limits:
          cpu: '12'        # Your desired CPU limit
          memory: 48Gi     # Your desired memory limit
        requests:
          cpu: '8'         # Your desired CPU request
          memory: 32Gi     # Your desired memory request
```

**Note**: Update the `metadata.name` to match your InferenceService name.

### Step 4: Deploy with Your Custom Configuration

Deploy using the `oc` or `kubectl` command:

```bash
oc apply -k .
```

## Using the Provided Examples

This directory contains pre-configured examples for each CPU model that you can use as templates:

### granite3.2-8b-cpu Example
```bash
cd examples/custom-resources/granite3.2-8b-cpu
# Edit resources-patch.yaml to adjust values
oc apply -k .
```

### llama3.2-1b-cpu Example
```bash
cd examples/custom-resources/llama3.2-1b-cpu
# Edit resources-patch.yaml to adjust values
oc apply -k .
```

### llama3.2-3b-cpu Example
```bash
cd examples/custom-resources/llama3.2-3b-cpu
# Edit resources-patch.yaml to adjust values
oc apply -k .
```

## Verification

After deploying, verify that your custom resources are applied:

```bash
# Check the InferenceService status
oc get inferenceservice -n vllm-tool-calling-demo

# Verify the pod resource configuration
oc describe pod -l serving.kserve.io/inferenceservice=granite32-8b-cpu -n vllm-tool-calling-demo
```

Look for the `Requests` and `Limits` sections in the pod description to confirm your custom values.

## Resource Sizing Guidelines

### Understanding Requests vs Limits

- **requests**: Guaranteed resources that Kubernetes reserves for the pod. The pod will not be scheduled if the cluster doesn't have this much available.
- **limits**: Maximum resources the pod can consume. The pod may be throttled (CPU) or killed (memory) if it exceeds these limits.

### Best Practices

1. Set `requests` lower than `limits` to allow some burst capacity
2. Base your initial values on the model size and expected workload
3. Monitor actual resource usage and adjust accordingly
4. Ensure your cluster nodes have sufficient capacity

### Model-Specific Recommendations

**granite3.2-8b** (larger model):
- Development: 6-8 CPUs, 24-32Gi memory
- Production: 12-16 CPUs, 48-64Gi memory

**llama3.2-1b** (smaller model):
- Development: 4-6 CPUs, 16-24Gi memory
- Production: 8-12 CPUs, 32-48Gi memory

**llama3.2-3b** (medium model):
- Development: 6-8 CPUs, 24-32Gi memory
- Production: 10-14 CPUs, 40-56Gi memory

## Troubleshooting

### Pod Fails to Schedule

If your pod shows a `Pending` status:

```bash
oc get events -n vllm-tool-calling-demo --sort-by='.lastTimestamp'
```

Look for messages like:
- `Insufficient cpu`: Your cluster doesn't have enough CPU available
- `Insufficient memory`: Your cluster doesn't have enough memory available

**Solutions**:
1. Reduce your resource requests
2. Add more nodes to your cluster
3. Remove or scale down other workloads

### Pod is OOMKilled (Out of Memory)

If your pod keeps restarting with OOMKilled errors:

```bash
oc logs <pod-name> -n vllm-tool-calling-demo --previous
```

**Solution**: Increase the memory limits in your `resources-patch.yaml`

### Performance Issues

If the model is slow or unresponsive:

1. Check if CPU is being throttled:
   ```bash
   kubectl top pod -n vllm-tool-calling-demo
   ```

2. If usage is consistently at the limit, increase CPU limits

## Advanced: Patching Multiple Resources

You can patch multiple fields in a single overlay. For example, to change both resources and environment variables:

```yaml
apiVersion: serving.kserve.io/v1beta1
kind: InferenceService
metadata:
  name: granite32-8b-cpu
spec:
  predictor:
    model:
      env:
        - name: VLLM_CPU_KVCACHE_SPACE
          value: '60'
      resources:
        limits:
          cpu: '12'
          memory: 48Gi
        requests:
          cpu: '8'
          memory: 32Gi
```

This approach works for any field in the InferenceService specification.
