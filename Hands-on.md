# Dealing with Helm Charts

## Charts creation and Management 

- Create a chart
```
helm create nginx-chart
```

- Keep all the files that are required and remove the rest

- Check the syntax
```
helm lint nginx-chart
```

- Check the templates after making the desired changes
```
helm template nginx nginx-chart
```

- Install the chart using the command below
```
helm install nginx nginx-chart
```

- We can list all the releases
```
helm list
```

- The chart can be viewed
```
helm show chart nginx-chart
```

- To view the values for the chart
```
helm show values nginx-chart
```

- To check the status of the chart
```
helm status nginx
```

- Check the desired pods running

- Modify the replicaCount to 2

- Upgrade the release using the command
```
helm upgrade nginx nginx-chart
```

- You can now check the history
```
helm history nginx-chart
```

- You can now see two revisions

- You can revert to the previous revision using the rollback command
```
helm rollback nginx 1
```

## Deploying across multiple environments 

- Create namespaces for different environments

- Make relevant changes inside the templates
```
{{- if .Values.namespace }}
  namespace: {{ .Values.namespace }}
{{- end }}
```

- For creating another release for the dev and prod environments, create a different values file
```
helm install dev-nginx nginx-chart/ -f values-dev.yaml
helm install prod-nginx nginx-chart/ -f values-prod.yaml
```

- We can see the details of the chart
```
helm show chart nginx-chart
```

## Dealing with Repos 

- Adding repos to the local Helm repo
```
helm repo add bitnami https://charts.bitnami.com/bitnami
```

- Update repos
```
helm repo update
```

- List configured repositories
```
helm repo list
```

- Remove a repository
```
helm repo remove bitnami
```

- Search for charts in added repos
```
helm search repo bitnami
```

- Search for charts in artifacthub.io
```
helm search hub bitnami
```

- Installing a repo
```
helm install my-nginx bitnami/nginx
```
