Status: Open

# Pull Request
[Parse .spec.features.domains.minio array elements by allanrogerr · Pull Request #39 · allanrogerr/operator](https://github.com/allanrogerr/operator/pull/39) 

# Issues
[features domain broken on Tenant helm chart · Issue #1354 · minio/operator](https://github.com/minio/operator/issues/1354) 

# Steps

1a. Commented out "destroy_kind" from testing/deploy-tenant.sh

b. Added snippet to examples/kustomization/tenant-lite/tenant.yaml under .spec.features
```
  features:
    domains:
      minio:
        - minio.tenant-lite.svc.cluster.local
        - test.tenant-lite.svc.cluster.local
        - new.tenant-lite.svc.cluster.local:9090
        - http://old.tenant-lite.svc.cluster.local
        - rbitrary.domain.local
        - minio.tenant-lite.svc.cluster.local
```

c. Run testing/deploy-tenant.sh

d. Observe tenant stalled due to an http endpoint detected, util tenant was fixed
<img width="782" alt="image" src="https://user-images.githubusercontent.com/16472240/210852479-a57207cb-29f8-4612-af21-7c91726ff1a0.png">


e. Once complete, observe MINIO_DOMAIN and MINIO_SERVER_URL set correctly with
``` 
k describe statefulset/storage-lite-pool-0 -n tenant-lite
```
<img width="1609" alt="image" src="https://user-images.githubusercontent.com/16472240/210855721-a270baf7-0354-4680-bfcb-c9c48c87468f.png">


f. Validate that MINIO_SERVER_URL is accessible with
```
k -n tenant-lite exec -it storage-lite-pool-0-0 -- /bin/sh
curl https://minio.tenant-lite.svc.cluster.local
```
<img width="698" alt="image" src="https://user-images.githubusercontent.com/16472240/210017675-dd6b1fa7-7aec-4f63-ad84-0e818bc80206.png">


g. Validate tenant console accessible
k port-forward service/storage-lite-console -n tenant-lite 9443 
Navigate to https://127.0.0.1:9443
<img width="1728" alt="image" src="https://user-images.githubusercontent.com/16472240/210861065-9c473aa6-6a8e-41f5-b87d-e648beda0ca0.png">




2a. Commented out "destroy_kind" from testing/check-helm.sh


b. Added snippet to helm/tenant/values.yaml
```
  features:
    domains:
      minio:
        - minio.default.svc.cluster.local
        - minio1.default.svc.cluster.local
        - test.default.svc.cluster.local
        - old.default.svc.cluster.local:9090
        - minio.default.svc.cluster.local
        - rbitrary.default.svc.cluster.local
        - default.svc.cluster.local
```


c. Run testing/check-helm.sh


d. Observe duplicate domain issue, until fixed in tenant
<img width="532" alt="image" src="https://user-images.githubusercontent.com/16472240/210856910-8258d292-38ae-4032-b152-979844ab00fa.png">


e. Once complete, observe MINIO_DOMAIN and MINIO_SERVER_URL set correctly with
``` 
k describe statefulset/minio1-pool-0 -n default
```
<img width="1590" alt="image" src="https://user-images.githubusercontent.com/16472240/210857376-498faaab-be92-4288-9193-77c4376571bb.png">


f. Validate that MINIO_SERVER_URL is accessible with
```
k -n default exec -it minio1-pool-0-0 -- /bin/sh
curl https://minio.default.svc.cluster.local
```
<img width="537" alt="image" src="https://user-images.githubusercontent.com/16472240/210020551-d32b5c01-61fe-4dfe-9b33-ce8f3409ed6e.png">


g. Validate tenant console accessible
k port-forward service/storage-lite-console -n tenant-lite 9443 
Navigate to https://127.0.0.1:9443

<img width="1728" alt="image" src="https://user-images.githubusercontent.com/16472240/210864737-a4612c95-61b2-4f39-8e17-a0f2e4d4d6f9.png">
