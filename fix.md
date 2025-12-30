# pv and pvc values missmatch 
- accessModes: ReadWriteOnce
- storageClassName: app-storage
- capacity: 1Gi
- labels: type: local

# configMap name missmatch
- name: app-configs -> app-config

# deployment
- replicas: 0 -> 1
- extra 's' on `template.metadata.labels: app: my-apps`, `image: nginx:1.27-alpines`, `app-configs`. `volumes.name: datas`
- containerPort: 8080 -> 80
- app-data-pvc -> app-pvc

# service
selector: app: my-app-service -> app: my-app
