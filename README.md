# infra-healenium-helm

## How to push helm chart

1 Build Helm Chart
```shell
cd charts
helm package healenium
```

2 Authenticate your Helm client to the Amazon ECR registry:
```shell
aws ecr get-login-password \
     --region us-west-2 | helm registry login \
     --username AWS \
     --password-stdin 610696436048.dkr.ecr.us-west-2.amazonaws.com
```

3 Push the Helm chart using the helm push command
```shell
helm push healenium-TAG.tgz oci://610696436048.dkr.ecr.us-west-2.amazonaws.com/
```
