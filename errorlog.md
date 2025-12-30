# ERROR
```bash
error validating "01-pv.yaml": error validating data: failed to download openapi: Get "http://localhost:8080/openapi/v2?timeout=32s": dial tcp [::1]:8080: connect: connection refused; if you choose to ignore these errors, turn validation off with --validate=false
error validating "02-pvc.yaml": error validating data: failed to download openapi: Get "http://localhost:8080/openapi/v2?timeout=32s": dial tcp [::1]:8080: connect: connection refused; if you choose to ignore these errors, turn validation off with --validate=false
error validating "03-configmap.yaml": error validating data: failed to download openapi: Get "http://localhost:8080/openapi/v2?timeout=32s": dial tcp [::1]:8080: connect: connection refused; if you choose to ignore these errors, turn validation off with --validate=false
error validating "04-deployment.yaml": error validating data: failed to download openapi: Get "http://localhost:8080/openapi/v2?timeout=32s": dial tcp [::1]:8080: connect: connection refused; if you choose to ignore these errors, turn validation off with --validate=false
error validating "05-service.yaml": error validating data: failed to download openapi: Get "http://localhost:8080/openapi/v2?timeout=32s": dial tcp [::1]:8080: connect: connection refused; if you choose to ignore these errors, turn validation off with --validate=false
```
# FIX
minikube start
-------
# ERROR
```bash
[qday@archlinux k8s-troubleshoot]$ kubectl apply -f .
persistentvolume/app-pv created
persistentvolumeclaim/app-pvc created
configmap/app-configs created
service/app-service created
The Deployment "app-deployment" is invalid: 
* spec.template.metadata.labels: Invalid value: {"app":"my-apps"}: `selector` does not match template `labels`
* spec.template.spec.containers[0].volumeMounts[0].name: Not found: "data"
```
# FIX