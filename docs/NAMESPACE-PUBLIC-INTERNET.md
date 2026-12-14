# Public internet for isolated namespaces (any port)

Isolated namespaces ([NAMESPACE-AUTO-ISOLATION.md](NAMESPACE-AUTO-ISOLATION.md)) have no outbound
access beyond themselves. This policy changes the default for **new** namespaces:

| From a new namespace to | Default | How to open it |
|---|---|---|
| Any public IP or domain, any TCP port | Allowed | nothing to do |
| Services in other namespaces | Blocked | `22-namespace-isolation.sh allow <ns> <other-ns>` |
| Private IPs (LAN, nodes, NodePorts) | Blocked | see [Allow an internal IP](#allow-an-internal-ip) |

Inbound rules are not changed.

> **Tested** on a Flannel cluster with a Deployment: public port 22 worked and calls to other
> namespaces failed. The other workload kinds, the existing-namespace steps and the internal-IP
> `ServiceEntry` have not been tested with this policy.

## How it works

The policy [`policies/psc-public-internet.yaml`](../policies/psc-public-internet.yaml):

1. labels each new namespace `psc.nubo-native-platform.io/public-internet=true`
2. adds `traffic.sidecar.istio.io/includeOutboundIPRanges` (the three private ranges) to the pod
   templates of Deployments, StatefulSets, DaemonSets, Jobs and CronJobs in labelled namespaces

The Istio proxy then handles only traffic to private addresses, where `REGISTRY_ONLY` still blocks
it. Public traffic skips the proxy.

The annotation must be on the **pod template**. Added to the Pod itself it comes after Istio has
injected the proxy, and is ignored.

## Before you apply

- Kyverno and auto-isolation are installed (`23-auto-isolation.sh install`).
- Your pod and service CIDRs are inside `10.0.0.0/8`, `172.16.0.0/12` or `192.168.0.0/16`.
  Otherwise add them to the annotation value, or other namespaces become reachable.

## Apply

```bash
kubectl apply -f policies/psc-public-internet.yaml
```

## Test

```bash
kubectl create namespace test-net
sleep 10
kubectl -n test-net create deployment c --image=curlimages/curl -- sleep 600
kubectl -n test-net rollout status deploy c

# public, non-web port: expect a line starting with SSH-2.0 (the timeout after it is normal)
kubectl -n test-net exec deploy/c -c curl -- curl -v --max-time 8 telnet://github.com:22

# cluster-internal, another namespace: expect an error
kubectl -n test-net exec deploy/c -c curl -- curl -sSk --max-time 8 https://kubernetes.default.svc

kubectl delete namespace test-net
kubectl delete validatingadmissionpolicybinding,validatingadmissionpolicy test-net-require-sidecar
```

## Existing namespaces

Label the namespace, then restart its workloads (this restarts the apps):

```bash
kubectl label namespace my-ns psc.nubo-native-platform.io/public-internet=true
kubectl -n my-ns rollout restart deploy,statefulset,daemonset
```

The namespace must already be isolated, otherwise this blocks nothing.

## Allow an internal IP

Add this to the workload's pod template. It opens **every port** on that address:

```yaml
metadata:
  annotations:
    traffic.sidecar.istio.io/excludeOutboundIPRanges: "192.0.2.10/32"   # example address
```

To open only certain ports, use a `ServiceEntry` instead:

```yaml
apiVersion: networking.istio.io/v1
kind: ServiceEntry
metadata:
  name: allow-internal-host
  namespace: my-ns
spec:
  exportTo: ["."]
  hosts: ["internal-host.internal"]   # placeholder name
  addresses: ["192.0.2.10/32"]
  ports:
  - { number: 443, name: tcp-443, protocol: TCP }
  location: MESH_EXTERNAL
  resolution: NONE
```

## Turn it off

- One new namespace: remove the label `psc.nubo-native-platform.io/public-internet`, remove the
  annotation from its pod templates, and restart.
- The default: `kubectl delete -f policies/psc-public-internet.yaml`. Workloads that already have
  the annotation keep it.

## Limits

- This is a **soft boundary**, enforced by the sidecar and not by the network.
- A workload can set the annotation itself, and the policy does not overwrite it.
- Public traffic bypasses the proxy, so it does not appear in Istio telemetry or Kiali as
  proxied traffic.
- Bare Pods (`kubectl run`) do not get the setting.
- If a GitOps tool manages a workload, check that it does not remove the annotation.
