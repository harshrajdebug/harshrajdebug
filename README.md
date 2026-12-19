I'm a final-year CS student at UPES, and I spend a lot of my time on open source Kubernetes projects. I got hooked on a certain kind of bug: the config looks fine, the API accepts it, and then something breaks once a real cluster tries to run it.

When I find one, I first try to break it myself on a local kind cluster. If I can't reproduce it, I don't trust my fix. Once I can, I dig through the code, fix it, and add a test that fails without the fix.

#### What I'm working towards

I've proposed three projects I'd really like to build:

- Running Kyverno's conformance tests through its CLI, to catch the places where the CLI and the cluster give different answers ([#19113](https://github.com/kyverno/kyverno/issues/19113))
- Checking Volcano's scheduler config before the scheduler starts using it ([#6500](https://github.com/volcano-sh/volcano/issues/6500))
- A test harness for PipeCD plugins that talks to them the same way piped does ([#7784](https://github.com/pipe-cd/pipecd/issues/7784))

I've built a rough prototype for each one, and they've already turned up real problems along the way.

#### A few bugs I've fixed

- In [PipeCD](https://github.com/pipe-cd/pipecd/pulls?q=is%3Apr+author%3Aharshrajdebug), one broken cluster used to cancel a whole multi-cluster deployment ([#7495](https://github.com/pipe-cd/pipecd/pull/7495)), and cancelling a Terraform apply could leave the state locked ([#7440](https://github.com/pipe-cd/pipecd/pull/7440)).
- In [Kyverno](https://github.com/kyverno/kyverno/pulls?q=is%3Apr+author%3Aharshrajdebug), a certain kind of MutatingPolicy could crash the admission webhook ([#17620](https://github.com/kyverno/kyverno/pull/17620)), and the CLI was silently skipping namespaced policies ([#17608](https://github.com/kyverno/kyverno/pull/17608)).
- In [Kubeflow](https://github.com/search?q=org%3Akubeflow+is%3Apr+author%3Aharshrajdebug&type=pullrequests)'s Spark Operator, a long application name could leave the job stuck in SUBMITTED ([#3296](https://github.com/kubeflow/spark-operator/pull/3296)).
- In [Volcano](https://github.com/volcano-sh/volcano/pulls?q=is%3Apr+author%3Aharshrajdebug), one bad UFM setting in the HyperNode discovery config could take down the entire controller manager ([#6057](https://github.com/volcano-sh/volcano/pull/6057)).

I've also sent fixes to [KEDA](https://github.com/kedacore/keda/pulls?q=is%3Apr+author%3Aharshrajdebug), [Prowler](https://github.com/prowler-cloud/prowler/pulls?q=is%3Apr+author%3Aharshrajdebug), [Trivy](https://github.com/aquasecurity/trivy-checks/pulls?q=is%3Apr+author%3Aharshrajdebug), [KubeEdge](https://github.com/kubeedge/kubeedge/pulls?q=is%3Apr+author%3Aharshrajdebug) and [kgateway](https://github.com/kgateway-dev/kgateway/pulls?q=is%3Apr+author%3Aharshrajdebug).

#### Rewarded by Google

Both Kyverno fixes above were rewarded under Google's Open Source Patch Rewards program, and Google published the write-ups on its bughunters repo: [the MutatingPolicy webhook crash](https://github.com/google/bughunters/blob/main/patch-rewards-program/rewarded-patches/kyverno/598449395.md) and [the CLI skipping namespaced policies](https://github.com/google/bughunters/blob/main/patch-rewards-program/rewarded-patches/kyverno/598090534.md).

#### Side projects

- **[sigstore-guard](https://github.com/harshrajdebug/sigstore-guard)**, an admission webhook that won't let a pod in unless its images are signed by someone you trust
- **[aws-misconfig-scanner](https://github.com/harshrajdebug/aws-misconfig-scanner)**, a read-only scanner for AWS accounts with 32 checks mapped to CIS and Security Hub
- **[phishnet](https://github.com/harshrajdebug/phishnet)**, a phishing detector that looks at a page's URL, how it looks and what it says, and tells you why it flagged it

<sub>[harshrajdebug.in](https://harshrajdebug.in) · harshrajdebug@gmail.com · [LinkedIn](https://www.linkedin.com/in/harsh2789)</sub>
