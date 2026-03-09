# GenStore Charts Umbrella Repository
Helm chart for GenStore services

## Charts lifecycle
![alt text](image.png)


## Pull Charts from ECR

```bash
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 168836624397.dkr.ecr.us-east-1.amazonaws.com
helm pull 168836624397.dkr.ecr.us-east-1.amazonaws.com/helm/{SERVICE_NAME}:{VERSION}
```