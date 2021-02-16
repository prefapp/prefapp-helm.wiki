Renders are chart helpers that receive an object and produce the appropriate standard k8s artifact.

Here is an example of a minimal deploy using Prefapp-helm render:
```yaml
{{- define "my.deploy.data" -}}
name: mydeploy
selector:
  app: nginx-app

containers:
- name: nginx
  image: nginx:1.19.6
{{- end -}}

{{ include "ph.deployment.render" (include "my.deploy.data" . | fromYaml ) }}
```
Whose rendered information would be:
```yaml
kind: Deployment
apiVersion: apps/v1

metadata:
  name: mydeploy
  labels:
  annotations:

spec:
  replicas: 1
  selector: 
    matchLabels: 
      app: nginx-app
  template: 
    metadata:
      labels: 
        app: nginx-app
      annotations:
    spec: 
      containers: 
          - name: nginx
            image: "nginx:1.19.6"
            imagePullPolicy: IfNotPresent
            env: 
            envFrom:    
            ports: 
            volumeMounts: 
            resources: 
              requests: 
                  {}
              limits: 
                  {} 
      imagePullSecrets: 
      volumes:
```

There is a different render for each of the kubernetes artifact: *ph.deployment.render*, *ph.service.render*, *ph.configmap.render*...

## Structure
The prefapp-helm-render expects an object with the following structure:





