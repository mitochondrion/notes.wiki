# GCP

## List K8 clusters/pool info
```bash
gcloud container clusters list
gcloud container node-pools list --cluster CLUSTER_NAME
gcloud container node-pools describe POOL_NAME --cluster CLUSTER_NAME
```