Status: Open

# Pull Request
[Parse .spec.features.domains.minio array elements by allanrogerr · Pull Request #39 · allanrogerr/operator](https://github.com/allanrogerr/operator/pull/39) 

# Issues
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
<img width="928" alt="image" src="https://user-images.githubusercontent.com/16472240/210017708-f7aab752-cbfc-444f-b294-29fdf63a8bcf.png">


e. Validate that MINIO_SERVER_URL is accessible with
```
k -n tenant-lite exec -it storage-lite-pool-0-0 -- /bin/sh
curl https://minio.tenant-lite.svc.cluster.local
```
<img width="698" alt="image" src="https://user-images.githubusercontent.com/16472240/210017675-dd6b1fa7-7aec-4f63-ad84-0e818bc80206.png">


2a. Commented out "destroy_kind" from testing/check-helm.sh

b. Added snippet to examples/kustomization/tenant-lite/tenant.yaml
```
    domains:
      minio:
        - minio.default.svc.cluster.local
        - minio1.default.svc.cluster.local
```

c. Run testing/check-helm.sh

d. Once complete, observe MINIO_DOMAIN and MINIO_SERVER_URL set correctly with
``` 
k describe statefulset/minio1-pool-0 -n default
```
<img width="885" alt="image" src="https://user-images.githubusercontent.com/16472240/210018828-d77006a0-3261-448e-b3a5-8e8a4238002d.png">


e. Validate that MINIO_SERVER_URL is accessible with
```
k -n default exec -it minio1-pool-0-0 -- /bin/sh
curl https://minio.default.svc.cluster.local
```
<img width="537" alt="image" src="https://user-images.githubusercontent.com/16472240/210020551-d32b5c01-61fe-4dfe-9b33-ce8f3409ed6e.png">

