### Hi, I'm István 👋

Platform engineer at Accenture in Hungary. I build internal developer platforms on
Kubernetes (AKS at work, GKE on the side) and send fixes upstream to the CNCF tools I run.

#### Merged upstream

[![DevStats](https://devstats.app/?username=IstvanCsVarga&theme=cncf)](https://github.com/Skarlso/devstats)

- **[argoproj/argo-rollouts](https://github.com/argoproj/argo-rollouts)**: clear canary traffic weights after switching a Rollout to blueGreen ([#5189](https://github.com/argoproj/argo-rollouts/pull/5189))
- **[open-telemetry/opentelemetry-go-compile-instrumentation](https://github.com/open-telemetry/opentelemetry-go-compile-instrumentation)**: keep `.otelc-build` by default for debugging ([#396](https://github.com/open-telemetry/opentelemetry-go-compile-instrumentation/pull/396))
- **[fluxcd/image-automation-controller](https://github.com/fluxcd/image-automation-controller)**: explicit timeouts on `Eventually` assertions in the reconciler tests ([#1020](https://github.com/fluxcd/image-automation-controller/pull/1020))
- **[cilium/little-vm-helper](https://github.com/cilium/little-vm-helper)**: use the runtime arch by default in `raw_configure` ([#611](https://github.com/cilium/little-vm-helper/pull/611)), README fixes ([#609](https://github.com/cilium/little-vm-helper/pull/609))
- **[cilium/fake](https://github.com/cilium/fake)**: migrate from `math/rand` to `math/rand/v2` ([#270](https://github.com/cilium/fake/pull/270))
- **[containerd/nerdctl](https://github.com/containerd/nerdctl)**: update the list of unimplemented Docker features ([#4809](https://github.com/containerd/nerdctl/pull/4809))
- **[cert-manager/website](https://github.com/cert-manager/website)**: replace node-markdown-spellcheck with cspell ([#2015](https://github.com/cert-manager/website/pull/2015))

#### Things I've built

- **[gke-platform](https://github.com/IstvanCsVarga/gke-platform)**: one YAML file per team gets a namespace with guardrails, Workload Identity and a backed-up CloudNativePG database. Terraform and Argo CD, no service account keys.
- **[platform-desk](https://github.com/IstvanCsVarga/platform-desk)**: three AI agents take a namespace and Postgres request from team chat to a merged pull request. The platform engineer approves the one step that changes anything.
- **[AzureKeyVaultExplorer](https://github.com/IstvanCsVarga/AzureKeyVaultExplorer)**: cross-platform Key Vault browser that runs on your Azure CLI login. No app registration, multi-tenant, one-click RBAC and firewall fixes.
- **[blastguard](https://github.com/IstvanCsVarga/blastguard)**: incident-response agent whose permissions are scoped to the incident, expire on their own, and need a human to approve anything destructive.

#### Stack

Kubernetes · Argo CD / Rollouts · Flux · Terraform · Azure (AKS) · GCP (GKE) · Prometheus · Grafana · OpenTelemetry · Istio · Sigstore · Go · TypeScript · Python

[istvanv.dev](https://istvanv.dev) · [LinkedIn](https://linkedin.com/in/istvan-csaba-varga) · [istvan@istvanv.dev](mailto:istvan@istvanv.dev)
