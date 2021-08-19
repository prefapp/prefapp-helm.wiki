# Basic structure
name: <sa-name>
annotations: {} # optional 
labels: {} # optional
automountServiceAccountToken: <bool> # default false
imagePullSecrets: [] # l => name of the secret
secrets: [] # l =>  name of the secret

# Example

```yaml

{{ define "my-sa.data" }}

name: my-sa
annotations: 
  an: "an1"
labels:
  lb: "la-1"
secrets:
  - secret1
  - secret2
imagePullSecrets:
  - secret-image-pull
  - secret-image-pull2
{{ end }}

{{ include "ph.sa.render" (include "myingress.ingress.data" . | fromYaml )  }}

```
