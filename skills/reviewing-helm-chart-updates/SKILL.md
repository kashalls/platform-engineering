---
name: reviewing-helm-chart-updates
description: Review a pull request that changes a Helm chart deployed through GitOps (a Flux HelmRelease or an Argo CD Helm Application), whether a Renovate chart bump or a hand-edited version or values change. Use when judging whether a chart update is safe to merge, finding a chart's upstream and its breaking changes between versions, diffing chart defaults and rendered output, finding images a chart moves without appearing in the diff, or checking what in the repo depends on a label, resource name, value or CRD field the chart changed. references/registry.md reads charts and their images with helm or crane; references/rendering.md renders and diffs a release at the old and new version.
---

# Reviewing Helm chart updates

A pull request that changes a chart's version or a release's values is a
rollout once merged: Flux or Argo CD upgrades the release within minutes,
so the review is the last gate. Secrets usually arrive as references
(ExternalSecret, SealedSecret, SOPS, `valuesFrom` a Secret): judge key
names and mappings from the manifests, never ask for the values.

Work through [the update](#the-update), [the chart's
changes](#the-charts-changes), [the render](#the-render) and [exposure
here](#exposure-here), then hold each finding to [what a check
proves](#what-a-check-proves).

## The update

Take from the title, body, labels and diff:

- the chart, its source (`HelmRepository`, `OCIRepository`, or an Argo CD
  `repoURL`) and the release or Application that consumes it;
- the old and new chart version, and the update type (major, minor,
  patch);
- any values change, inline or in a `valuesFrom` ConfigMap or Secret
  reference, and any change to `postRenderers` or Argo CD `parameters`.

A Renovate PR's body carries a collapsed **Release Notes** section with
upstream excerpts. Read it first. Go upstream when it is missing,
truncated or ambiguous, and always for a major update or a jump over
several versions: read every intermediate release, because breaking
changes land in the middle.

The repository's Renovate config (`renovate.json`, `.renovaterc.json5`,
or the `renovate` key in `package.json`) says how the update is treated:
an `automerge` rule means the review is the last look before an
unattended merge; a `groupName` rule means the PR moves several charts at
once, each of which the review covers. The `renovate` skill covers the
config itself.

## The chart's changes

### Finding the upstream

- `Chart.yaml`'s `sources` and `home` name the chart's repository; read
  them from the registry without a checkout, as `references/registry.md`
  describes.
- Chart `version` and `appVersion` move separately. Read the chart's
  changelog, and the application's too when `appVersion` moved.
- A chart pulled from a mirror or a vendor's repackaging is still the
  upstream project's chart: find that project from `sources` and read its
  changelog there, not the mirror's commit log.
- A repository that publishes many charts prefixes release tags with the
  chart name (`<chart>-1.2.3`, not `v1.2.3`). When a release is not found,
  `gh release list -R <owner>/<repo>` and look for the chart name.
- A release note that says "see #2785" is read with `gh issue view` or
  `gh pr view`. Take an issue to the merged PR that closed it
  (`gh pr list -R <owner>/<repo> --search "#<n>" --state merged`): the PR
  says what changed and in what scope, where the issue and the note may not.

### What breaks

Flag in each release:

- `BREAKING CHANGE`, `⚠` or `!:` markers;
- removed or renamed values, and new required values with no default;
- changed defaults: authentication, storage class, ports, probes,
  resources, security context, replica count;
- a raised `kubeVersion` in `Chart.yaml`, or a required Flux, Argo CD,
  OpenShift or operator version;
- CRD changes: Helm installs CRDs from `crds/` once and never upgrades
  them, so a chart that changes them needs the release's CRD policy
  (Flux `install.crds`/`upgrade.crds`, or CRDs shipped as templates) to
  apply them, or a separate step;
- one-way schema or data migrations, often run as a hook Job;
- label values that changed while the key stayed, and resource names that
  dropped or gained a prefix (often a `fullnameOverride` or
  `nameOverride` behavior change), which break anything selecting on or
  referring to the old value while a search for the key still matches;
- a selector change on a Deployment or StatefulSet: selectors are
  immutable, so the upgrade fails until the object is recreated.

Minor and patch releases carry breaking changes too. "Chart name prefix
removed" is ambiguous between label values and resource names: settle it
from the chart's template at the new tag, not the sentence.

On OpenShift, a chart that starts setting a fixed `runAsUser`, `fsGroup`,
`hostPath`, or added capabilities will be rejected under `restricted-v2`
even though it renders cleanly; the render does not run admission. See the
`openshift` skill's SCC reference.

### Images the diff does not show

A chart update moves images that appear nowhere in the diff: the default
`image.tag` (often `appVersion`), sidecars and init containers, and images
for workloads an operator chart manages. Diff `helm show values` at both
versions and name each image that moved, with its old and new version,
unless the release's values pin it. Nothing in the repository pins these,
so Renovate never raises them and the review is the only place they show.
Check a moved image's platforms against the cluster's node architectures
as `references/registry.md` describes.

## The render

Render the release at the old and new version with this repository's
values and diff the output, as `references/rendering.md` describes. The
render is where renamed resources, changed labels, new or removed objects
and changed defaults show up concretely; take names and labels for the
search below from it rather than from a reading of the template.

## Exposure here

The question is not whether this repository sets the old thing but whether
anything here depends on it. Search the manifests tree for:

- **a label key or value**: whatever selects on it, such as `matchLabels`
  and `selector` fields of Services, ServiceMonitors and PodMonitors,
  NetworkPolicies and PodDisruptionBudgets, and label matchers in PromQL
  rules and dashboards;
- **a resource name**: whatever refers to it, such as Ingress, Route and
  HTTPRoute backends, cross-namespace DNS
  (`<name>.<namespace>.svc.cluster.local`), Flux `dependsOn` and
  `healthChecks`, and Argo CD `ignoreDifferences` and sync-wave ordering;
- **a value or CRD field**: the release's `values`, `valuesFrom`,
  `postRenderers` (Flux) or `helm.valuesObject` and `parameters` (Argo CD),
  kustomize patches, including patches a parent applies to every release
  (a Flux Kustomization's `patches`, a FluxInstance's kustomize patches,
  an ApplicationSet template), and the custom resources other apps create
  from the chart's CRDs (`apiVersion: <group>/...`).

A breaking change that touches nothing here is not a finding: one
sentence, with the search that came up empty, is enough.

An app configured through its own UI keeps that configuration on its
volume or in its database, not in git, so a search of this repository
proves nothing about it: an affected integration or setting there is one
the review could not verify.

Before prescribing a renamed or new value, confirm it from the upstream
PR's diff or from the chart's template or `values.yaml` at the new tag,
read raw with:

```
gh api -H "Accept: application/vnd.github.raw+json" "repos/<owner>/<repo>/contents/<path>?ref=<tag>"
```

Without that, make it a check to do after the merge rather than an edit; a
wrong edit that gets applied is worse than none.

Anchor a finding to the changed line in the diff; name the dependent file
and line in its explanation.

## What a check proves

- Write an inference out, and only one the evidence carries. A successful
  render of the new chart proves the version exists and the values fit its
  schema. A default the chart changes to a value this repository already
  sets explicitly changes nothing here; a prerequisite that comes with it,
  such as a Kubernetes version, is checked on its own.
- Check a version requirement against the version the repository targets,
  read from where it pins it. A target in git is not proof that a rollout
  reached every cluster: say that the line rests on the target.
- Put the evidence in the claim: the value found and the file it came
  from, or the source that says so. "`auth.enabled: true` already set in
  the HelmRelease values" carries its proof; "auth checked" does not.
- What the repository cannot show is not a check: say what could not be
  verified and what to look at after the merge.
