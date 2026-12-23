# fluxcd (retired)

This was the FluxCD GitOps repo for the devops-training AKS clusters, run
side by side with Argo CD as a comparison. Flux is no longer used:

- nginx and apache moved to Argo CD:
  [mmirceta/argocd](https://github.com/mmirceta/argocd).
- Headlamp (the Flux web UI at flux.mapko.dev) was removed.
- Flux itself is removed by Terraform in
  [devops-training-project](https://github.com/mmirceta/devops-training-project)
  (landing-zone/k8s/dev/07-flux).

`dev/kustomization.yaml` is empty on purpose: as long as Flux still runs,
it then applies nothing. The history of this repo shows the old layout
(`base/<app>/` + `<env>/<app>/` Kustomize overlays) and Headlamp setup.
