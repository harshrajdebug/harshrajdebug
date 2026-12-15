I'm a final-year CS student who spends most of my time inside Kubernetes control planes: controllers, schedulers, admission webhooks and policy engines. I like the bugs that only show up once a real cluster is running.

My routine is simple. I reproduce the problem on kind, find where it goes wrong in the code, and send the fix with a test that fails without it.

#### What I'd like to build next

- **Kyverno:** run the conformance tests through the CLI to find where the CLI and the cluster disagree ([#19113](https://github.com/kyverno/kyverno/issues/19113))
- **Volcano:** check the scheduler configuration before the scheduler uses it ([#6500](https://github.com/volcano-sh/volcano/issues/6500))
- **PipeCD:** a test harness for plugins that talks to them the way piped does ([#7784](https://github.com/pipe-cd/pipecd/issues/7784))

Each has a working prototype, and each has already turned up real bugs.

#### Where I contribute

**[PipeCD](https://github.com/pipe-cd/pipecd/pulls?q=is%3Apr+author%3Aharshrajdebug)**, 8 merged. One failing cluster no longer cancels a whole multi-cluster stage ([#7495](https://github.com/pipe-cd/pipecd/pull/7495)), and a cancelled Terraform apply now releases its state lock ([#7440](https://github.com/pipe-cd/pipecd/pull/7440)).

**[Kyverno](https://github.com/kyverno/kyverno/pulls?q=is%3Apr+author%3Aharshrajdebug)**, 6 merged. A MutatingPolicy with object initializers in its patch used to crash the admission webhook ([#17620](https://github.com/kyverno/kyverno/pull/17620)), and the CLI was quietly skipping namespaced policies ([#17608](https://github.com/kyverno/kyverno/pull/17608)).

**[Kubeflow](https://github.com/search?q=org%3Akubeflow+is%3Apr+author%3Aharshrajdebug&type=pullrequests)**, 3 merged across Trainer, the Spark Operator and Hub. Long Spark application names no longer leave jobs stuck in SUBMITTED ([spark-operator#3296](https://github.com/kubeflow/spark-operator/pull/3296)).

**[Volcano](https://github.com/volcano-sh/volcano/pulls?q=is%3Apr+author%3Aharshrajdebug)**, 1 merged. A missing or malformed UFM endpoint in the HyperNode discovery config no longer takes down the whole controller manager ([#6057](https://github.com/volcano-sh/volcano/pull/6057)).

Also merged in [KEDA](https://github.com/kedacore/keda/pulls?q=is%3Apr+author%3Aharshrajdebug), [Prowler](https://github.com/prowler-cloud/prowler/pulls?q=is%3Apr+author%3Aharshrajdebug), [Trivy checks](https://github.com/aquasecurity/trivy-checks/pulls?q=is%3Apr+author%3Aharshrajdebug), [KubeEdge](https://github.com/kubeedge/kubeedge/pulls?q=is%3Apr+author%3Aharshrajdebug) and [kgateway](https://github.com/kgateway-dev/kgateway/pulls?q=is%3Apr+author%3Aharshrajdebug). More are in review.

#### Things I've built

- **[sigstore-guard](https://github.com/harshrajdebug/sigstore-guard):** an admission webhook that only lets a pod in if its images are signed by someone you trust
- **[aws-misconfig-scanner](https://github.com/harshrajdebug/aws-misconfig-scanner):** a read-only AWS scanner with 32 checks mapped to CIS and Security Hub
- **[phishnet](https://github.com/harshrajdebug/phishnet):** an explainable phishing detector that weighs a page's URL, its look and its text together

<sub>[harshrajdebug.in](https://harshrajdebug.in) · harshrajdebug@gmail.com · [LinkedIn](https://www.linkedin.com/in/harsh2789)</sub>
