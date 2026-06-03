## Manifests overview

This folder contains Kubernetes/OpenShift manifests organized by namespace. Use `oc apply -f <file>` or `oc apply -f <directory>` to deploy.

### data

- [manifests/data/hdfs.yaml](manifests/data/hdfs.yaml) — HDFS StatefulSet (placeholder)
- [manifests/data/spark-operator.yaml](manifests/data/spark-operator.yaml) — Spark Operator deployment (placeholder)
- [manifests/data/feast.yaml](manifests/data/feast.yaml) — Feast (feature store) deployment (placeholder)

### experimentation

- [manifests/experimentation/notebooks.yaml](manifests/experimentation/notebooks.yaml) — Kubeflow Notebook deployment + Service + Route
- [manifests/experimentation/evidently.yaml](manifests/experimentation/evidently.yaml) — Evidently (validation/drift) deployment (placeholder)

### training

- [manifests/training/kubeflow-trainer.yaml](manifests/training/kubeflow-trainer.yaml) — Training Job (placeholder)
- [manifests/training/hub.yaml](manifests/training/hub.yaml) — Kubeflow Hub (model registry) deployment (placeholder)

### serving

- [manifests/serving/kserve.yaml](manifests/serving/kserve.yaml) — KServe deployment + Service + Route (placeholder)

### monitoring

- [manifests/monitoring/prometheus.yaml](manifests/monitoring/prometheus.yaml) — Prometheus ConfigMap + Deployment + Service
- [manifests/monitoring/grafana.yaml](manifests/monitoring/grafana.yaml) — Grafana Deployment + Service + Route
- [manifests/monitoring/jaeger.yaml](manifests/monitoring/jaeger.yaml) — Jaeger Deployment + Service + Route

---

If you want, I can:
- add real images and resource requests/limits
- add PVCs, Secrets and RBAC for production
- create a single `oc apply -R -f manifests/` deployment script

## Full YAML contents

Below are the full contents of each YAML file in the `manifests/` tree.

### manifests/data/hdfs.yaml

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
	name: hdfs
	namespace: data
spec:
	selector:
		matchLabels:
			app: hdfs
	serviceName: "hdfs"
	replicas: 1
	template:
		metadata:
			labels:
				app: hdfs
		spec:
			containers:
			- name: hdfs
				image: busybox
				command: ["/bin/sh","-c","sleep 3650d"]
				volumeMounts:
				- name: data
					mountPath: /data
	volumeClaimTemplates:
	- metadata:
			name: data
		spec:
			accessModes: ["ReadWriteOnce"]
			resources:
				requests:
					storage: 10Gi
```

### manifests/data/spark-operator.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
	name: spark-operator
	namespace: data
spec:
	replicas: 1
	selector:
		matchLabels:
			app: spark-operator
	template:
		metadata:
			labels:
				app: spark-operator
		spec:
			containers:
			- name: spark-operator
				image: busybox
				command: ["/bin/sh","-c","sleep 3650d"]
```

### manifests/data/feast.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
	name: feast
	namespace: data
spec:
	replicas: 1
	selector:
		matchLabels:
			app: feast
	template:
		metadata:
			labels:
				app: feast
		spec:
			containers:
			- name: feast
				image: busybox
				command: ["/bin/sh","-c","sleep 3650d"]
```

### manifests/experimentation/notebooks.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
	name: kubeflow-notebook
	namespace: experimentation
spec:
	replicas: 1
	selector:
		matchLabels:
			app: kubeflow-notebook
	template:
		metadata:
			labels:
				app: kubeflow-notebook
		spec:
			containers:
			- name: notebook
				image: jupyter/minimal-notebook
				ports:
				- containerPort: 8888

---
apiVersion: v1
kind: Service
metadata:
	name: kubeflow-notebook-svc
	namespace: experimentation
spec:
	selector:
		app: kubeflow-notebook
	ports:
	- port: 8888
		targetPort: 8888

---
apiVersion: route.openshift.io/v1
kind: Route
metadata:
	name: kubeflow-notebook-route
	namespace: experimentation
spec:
	to:
		kind: Service
		name: kubeflow-notebook-svc
	port:
		targetPort: 8888
```

### manifests/experimentation/evidently.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
	name: evidently
	namespace: experimentation
spec:
	replicas: 1
	selector:
		matchLabels:
			app: evidently
	template:
		metadata:
			labels:
				app: evidently
		spec:
			containers:
			- name: evidently
				image: busybox
				command: ["/bin/sh","-c","sleep 3650d"]
```

### manifests/training/kubeflow-trainer.yaml

```yaml
apiVersion: batch/v1
kind: Job
metadata:
	name: kubeflow-trainer
	namespace: training
spec:
	template:
		metadata:
			labels:
				app: kubeflow-trainer
		spec:
			restartPolicy: OnFailure
			containers:
			- name: trainer
				image: busybox
				command: ["/bin/sh","-c","echo 'training (placeholder)'; sleep 30"]
```

### manifests/training/hub.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
	name: kubeflow-hub
	namespace: training
spec:
	replicas: 1
	selector:
		matchLabels:
			app: kubeflow-hub
	template:
		metadata:
			labels:
				app: kubeflow-hub
		spec:
			containers:
			- name: hub
				image: busybox
				command: ["/bin/sh","-c","sleep 3650d"]
```

### manifests/serving/kserve.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
	name: kserve
	namespace: serving
spec:
	replicas: 1
	selector:
		matchLabels:
			app: kserve
	template:
		metadata:
			labels:
				app: kserve
		spec:
			containers:
			- name: kserve
				image: busybox
				command: ["/bin/sh","-c","sleep 3650d"]

---
apiVersion: v1
kind: Service
metadata:
	name: kserve-svc
	namespace: serving
spec:
	selector:
		app: kserve
	ports:
	- port: 80
		targetPort: 8080

---
apiVersion: route.openshift.io/v1
kind: Route
metadata:
	name: kserve-route
	namespace: serving
spec:
	to:
		kind: Service
		name: kserve-svc
	port:
		targetPort: 80
```

### manifests/monitoring/prometheus.yaml

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
	name: prometheus-config
	namespace: monitoring
data:
	prometheus.yml: |
		global:
			scrape_interval: 15s
		scrape_configs:
			- job_name: 'kubernetes'
				static_configs:
					- targets: ['localhost:9090']

---
apiVersion: apps/v1
kind: Deployment
metadata:
	name: prometheus
	namespace: monitoring
	labels:
		app: prometheus
spec:
	replicas: 1
	selector:
		matchLabels:
			app: prometheus
	template:
		metadata:
			labels:
				app: prometheus
		spec:
			containers:
			- name: prometheus
				image: prom/prometheus:v2.44.0
				args:
				- --config.file=/etc/prometheus/prometheus.yml
				ports:
				- containerPort: 9090
				volumeMounts:
				- name: config
					mountPath: /etc/prometheus
					readOnly: true
			restartPolicy: Always
			volumes:
			- name: config
				configMap:
					name: prometheus-config

---
apiVersion: v1
kind: Service
metadata:
	name: prometheus-svc
	namespace: monitoring
spec:
	selector:
		app: prometheus
	ports:
	- name: web
		port: 9090
		targetPort: 9090
```

### manifests/monitoring/grafana.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
	name: grafana
	namespace: monitoring
spec:
	replicas: 1
	selector:
		matchLabels:
			app: grafana
	template:
		metadata:
			labels:
				app: grafana
		spec:
			containers:
			- name: grafana
				image: grafana/grafana:10.0.0
				ports:
				- containerPort: 3000

---
apiVersion: v1
kind: Service
metadata:
	name: grafana-svc
	namespace: monitoring
spec:
	selector:
		app: grafana
	ports:
	- port: 3000
		targetPort: 3000

---
apiVersion: route.openshift.io/v1
kind: Route
metadata:
	name: grafana-route
	namespace: monitoring
spec:
	to:
		kind: Service
		name: grafana-svc
	port:
		targetPort: 3000
```

### manifests/monitoring/jaeger.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
	name: jaeger
	namespace: monitoring
spec:
	replicas: 1
	selector:
		matchLabels:
			app: jaeger
	template:
		metadata:
			labels:
				app: jaeger
		spec:
			containers:
			- name: jaeger
				image: jaegertracing/all-in-one:1.41
				ports:
				- containerPort: 16686

---
apiVersion: v1
kind: Service
metadata:
	name: jaeger-svc
	namespace: monitoring
spec:
	selector:
		app: jaeger
	ports:
	- port: 16686
		targetPort: 16686

---
apiVersion: route.openshift.io/v1
kind: Route
metadata:
	name: jaeger-route
	namespace: monitoring
spec:
	to:
		kind: Service
		name: jaeger-svc
	port:
		targetPort: 16686
```

