I work on Kubernetes control planes: controllers, schedulers, admission webhooks and policy engines, and the failures that only show up once a cluster is actually running.

Mostly Go, some Python. A fix starts from a reproduction, usually on kind or envtest, and comes with a test that fails without it.

#### Ideas I've proposed

- **Kyverno:** replay the Chainsaw conformance tests through the CLI to catch where the CLI and the cluster disagree ([#19113](https://github.com/kyverno/kyverno/issues/19113))
- **Volcano:** validate the scheduler configuration before the scheduler uses it ([#6500](https://github.com/volcano-sh/volcano/issues/6500))
- **PipeCD:** test plugin binaries through the gRPC API that piped uses, with end-to-end and failure scenarios in CI ([#7784](https://github.com/pipe-cd/pipecd/issues/7784))

Each one comes with a working prototype and the bugs it has already found.

#### Upstream

**[PipeCD](https://github.com/pipe-cd/pipecd/pulls?q=is%3Apr+author%3Aharshrajdebug)** · Go · Kubernetes / Terraform / ECS

8 merged. One failing cluster no longer cancels the other targets of a multi-cluster stage ([#7495](https://github.com/pipe-cd/pipecd/pull/7495)). A cancelled Terraform stage now interrupts the apply gracefully, so the state lock is released ([#7440](https://github.com/pipe-cd/pipecd/pull/7440)). ECS rollbacks no longer report Synced on the old revision ([#7412](https://github.com/pipe-cd/pipecd/pull/7412)). Also the event watcher's regex rewrite ([#7607](https://github.com/pipe-cd/pipecd/pull/7607)), Terraform drift detection ([#7463](https://github.com/pipe-cd/pipecd/pull/7463)) and plan output ([#7528](https://github.com/pipe-cd/pipecd/pull/7528)), Helm charts from insecure repositories ([#7477](https://github.com/pipe-cd/pipecd/pull/7477)) and the multi-target kubectl version ([#7525](https://github.com/pipe-cd/pipecd/pull/7525)).

In review: a piped restart in the middle of a stage no longer turns into a rollback ([#7443](https://github.com/pipe-cd/pipecd/pull/7443)), and prune no longer deletes resources that were just applied without a namespace ([#7615](https://github.com/pipe-cd/pipecd/pull/7615)), plus [#7499](https://github.com/pipe-cd/pipecd/pull/7499), [#7501](https://github.com/pipe-cd/pipecd/pull/7501) and [#7527](https://github.com/pipe-cd/pipecd/pull/7527).

**[Kyverno](https://github.com/kyverno/kyverno/pulls?q=is%3Apr+author%3Aharshrajdebug)** · Go · CEL

6 merged. A MutatingPolicy whose JSON patch holds object initializers no longer panics the admission webhook and the reports controller ([#17620](https://github.com/kyverno/kyverno/pull/17620), backported in [#18156](https://github.com/kyverno/kyverno/pull/18156)). In the CLI, namespaced validating policies are now actually evaluated ([#17608](https://github.com/kyverno/kyverno/pull/17608), [#17612](https://github.com/kyverno/kyverno/pull/17612)) and each MutatingPolicy result is counted once ([#17838](https://github.com/kyverno/kyverno/pull/17838)). Also fixed the image verification conformance tests that had main failing ([#17916](https://github.com/kyverno/kyverno/pull/17916)).

In review: the CLI loads MutatingAdmissionPolicy v1beta1 and v1, not only v1alpha1 ([#19103](https://github.com/kyverno/kyverno/pull/19103)), namespaced policies stay in their own namespace in the CLI ([#17831](https://github.com/kyverno/kyverno/pull/17831)), and an exception that needs Kyverno's CEL libraries no longer breaks the generated admission policy ([#18251](https://github.com/kyverno/kyverno/pull/18251)).

**[Kubeflow](https://github.com/search?q=org%3Akubeflow+is%3Apr+author%3Aharshrajdebug&type=pullrequests)** · Go · Trainer / Spark Operator / Hub

3 merged. OptimizationJob names are validated at admission and algorithm service names stay unique ([trainer#4155](https://github.com/kubeflow/trainer/pull/4155)). Long Spark application names no longer leave the driver ingress Service unnamed and the application stuck in SUBMITTED ([spark-operator#3296](https://github.com/kubeflow/spark-operator/pull/3296)). The model registry checks that an inference service points at a model and version that exist ([hub#3521](https://github.com/kubeflow/hub/pull/3521)).

In review: a TrainJob ignores a JobSet it does not control ([trainer#4443](https://github.com/kubeflow/trainer/pull/4443)), OptimizationJobs reject DRA fields while the feature gate is off ([trainer#4414](https://github.com/kubeflow/trainer/pull/4414)), a TrainJob rejects env names and resources a Pod can never accept ([trainer#4293](https://github.com/kubeflow/trainer/pull/4293)), and the Spark Operator validates Service fields at admission ([spark-operator#3298](https://github.com/kubeflow/spark-operator/pull/3298)) and picks up an edited schedule right away ([spark-operator#3335](https://github.com/kubeflow/spark-operator/pull/3335)).

**[Volcano](https://github.com/volcano-sh/volcano/pulls?q=is%3Apr+author%3Aharshrajdebug)** · Go · scheduler

1 merged. A missing or non-string UFM endpoint in the HyperNode discovery config no longer panics the controller manager and takes the Job, Queue and PodGroup controllers down with it ([#6057](https://github.com/volcano-sh/volcano/pull/6057)).

In review: gang reclaim evicting the same job forever ([#6046](https://github.com/volcano-sh/volcano/pull/6046)), a negative minResources panicking the scheduler ([#6189](https://github.com/volcano-sh/volcano/pull/6189)), HyperNode member matching ([#6002](https://github.com/volcano-sh/volcano/pull/6002)), namespace queue metrics ([#6064](https://github.com/volcano-sh/volcano/pull/6064)) and colocation config ties ([#6120](https://github.com/volcano-sh/volcano/pull/6120)).

**[KEDA](https://github.com/kedacore/keda/pulls?q=is%3Apr+author%3Aharshrajdebug)** · Go · gRPC

2 merged. The external scaler's pool closes a gRPC connection once the last scaler using it closes ([#8193](https://github.com/kedacore/keda/pull/8193)), with tests that pin the pool lifecycle and the TLS error path ([#8213](https://github.com/kedacore/keda/pull/8213)).

**[Prowler](https://github.com/prowler-cloud/prowler/pulls?q=is%3Apr+author%3Aharshrajdebug)** and **[Trivy checks](https://github.com/aquasecurity/trivy-checks/pulls?q=is%3Apr+author%3Aharshrajdebug)** · Python / Rego · AWS

3 merged. Security group checks treat CIDRs that together cover every address, like 0.0.0.0/1 plus 128.0.0.0/1, as open to the internet ([prowler#13191](https://github.com/prowler-cloud/prowler/pull/13191), [trivy-checks#657](https://github.com/aquasecurity/trivy-checks/pull/657)), and Prowler also checks managed prefix lists ([prowler#13206](https://github.com/prowler-cloud/prowler/pull/13206)).

**[KubeEdge](https://github.com/kubeedge/kubeedge/pulls?q=is%3Apr+author%3Aharshrajdebug)** and **[kgateway](https://github.com/kgateway-dev/kgateway/pulls?q=is%3Apr+author%3Aharshrajdebug)** · Go

2 merged. Edge nodes fall back to the cached service account token when a refresh fails ([kubeedge#7307](https://github.com/kubeedge/kubeedge/pull/7307)). Backend TLS matches each verifySubjectAltNames entry against the right SAN type, so SPIFFE, IP and email identities now verify ([kgateway#14760](https://github.com/kgateway-dev/kgateway/pull/14760)).

In review: [kubeedge#7306](https://github.com/kubeedge/kubeedge/pull/7306), [kgateway#14749](https://github.com/kgateway-dev/kgateway/pull/14749), [openkruise/agents#1001](https://github.com/openkruise/agents/pull/1001) and [kubernetes-csi/docs#646](https://github.com/kubernetes-csi/docs/pull/646).

#### Built

**[sigstore-guard](https://github.com/harshrajdebug/sigstore-guard)** · Go · Sigstore

A validating admission webhook that admits a pod only when its images carry a Sigstore signature from an accepted signer.

**[aws-misconfig-scanner](https://github.com/harshrajdebug/aws-misconfig-scanner)** · Python · AWS

A read-only scanner with 32 checks mapped to CIS AWS Foundations and Security Hub. It runs across accounts and was validated on a live account and against Prowler.

**[phishnet](https://github.com/harshrajdebug/phishnet)** · Python · PyTorch

A cross-modal attention model for explainable, real-time phishing detection.

#### Lately

The gap between what a control plane accepts and what it can actually run, and the places where a tool's offline answer disagrees with the cluster.

<sub>[harshrajdebug.in](https://harshrajdebug.in) · harshrajdebug@gmail.com · [LinkedIn](https://www.linkedin.com/in/harsh2789)</sub>
