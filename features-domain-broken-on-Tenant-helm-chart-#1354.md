Status: Open

# Pull Request: 
[Parse .spec.features.domains.minio array elements by allanrogerr · Pull Request #39 · allanrogerr/operator](https://github.com/allanrogerr/operator/pull/39) 

# Issues: 
[features domain broken on Tenant helm chart · Issue #1354 · minio/operator](https://github.com/minio/operator/issues/1354) 

# Steps

1a. Commented out "destroy_kind" from testing/deploy-tenant.sh

b. Added snippet to examples/kustomization/tenant-lite/tenant.yaml
```
    domains:
      minio:
        - minio.tenant-lite.svc.cluster.local
        - test.tenant-lite.svc.cluster.local
```

c. Run testing/deploy-tenant.sh

d. Once complete, observe MINIO_DOMAIN and MINIO_SERVER_URL set correctly with
``` 
k describe statefulset/storage-lite-pool-0 -n tenant-lite
```

e. Validate that MINIO_SERVER_URL is accessible

2a. Commented out "destroy_kind" from testing/check-helm.sh

```
    domains:
      minio:
        - minio.tenant-lite.svc.cluster.local
        - test.tenant-lite.svc.cluster.local
```

c. Run testing/check-helm.sh

d. Once complete, observe MINIO_DOMAIN and MINIO_SERVER_URL set correctly with
``` 
k describe statefulset/minio1-pool-0 -n default
```

e. Validate that MINIO_SERVER_URL is accessible