# infra-healenium-helm

## How to push new helm chart version

1. Update chart version to new version in `charts/healenium/Chart.yaml`
    ```
    ...
    description: Healenium Helm chart for Kubernetes
    version: 0.1.0 # This String need to update
    sources:
    ...
    ```

2. Create and push new tag
    ```sh
    git tag 0.1.0
    git push origin 0.1.0
    ```

3. GitHub Actions build and push new version of Helm Chart
