- The goal of this PR is to close issue: https://github.com/prefapp/demo-state/issues/297
- The idea of these new feature is to share a curl test template between multiple umbrella charts by storing it in prefapp-helm.
- The template is called `ph.curl_test.template` and it uses `ph.test.render` underneath.

Here is an example of how to use it (it will be placed in the wiki after this PR is approved and merged):
```

# file: <chart_name>/templates/tests/curl_info.yaml
{{- define "base.curl_tests" -}}
name: {{ .Release.Name}}-{{.Chart.Name }}-test_name
curl_options:
  verb: "POST"
  headers: 
    - "Content-Type: text/html"
    - "Server: ACME"
  url: {{ printf "http://%s-%s%s" .Release.Name  .Chart.Name "/info" }}
{{- end -}}

{{ include "ph.curl_test.template" ( include "base.curl_tests" . | fromYaml )}}

```

It outputs:
```
# Source: test-curl/templates/tests/curl_info.yaml
apiVersion: v1
kind: Pod
metadata:
  name:   name: RELEASE-NAME-test-curl-test_name
  annotations: 
    helm.sh/hook: test
    helm.sh/hook-delete-policy: before-hook-creation,hook-succeeded
 
spec: 
  containers: 
      - name: test
        image: "curlimages/curl"
        imagePullPolicy: IfNotPresent
  
        args: 
          - "-X"
          - "POST"
          - "-H"
          - "Content-Type: text/html"
          - "-H"
          - "Server: ACME"
          - "http://RELEASE-NAME-test-curl/info"
       
        env: 
        envFrom: 
        ports: 
        volumeMounts:    
        resources: 
          requests: 
              {}
          limits: 
              {} 
  restartPolicy: Never
  imagePullSecrets: 
  volumes:

```