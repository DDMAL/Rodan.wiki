Rodan is deployed to **Kubernetes (k3s)**. The authoritative deploy runbook and manifests live in the repo, not the wiki:

- **[k8s/README.md](https://github.com/DDMAL/Rodan/blob/develop/k8s/README.md)** — deploy runbook + the `k8s/` manifests.
- **[.github/workflows/build-and-deploy.yml](https://github.com/DDMAL/Rodan/blob/develop/.github/workflows/build-and-deploy.yml)** — CI that builds images to GHCR and rolls them out with `kubectl set image`.

The older Docker-Swarm / DockerHub deployment pages in this wiki are kept for history only.
