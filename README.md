# k8s-demo-app

Demo-Anwendung (Node.js-Webapp + MongoDB) für den Einstieg in Kubernetes, Helm und Argo CD (DevOps, Tag 19 und 20).

## Aufbau

```
manifests/
├── nodeport/                  # Variante 1: Zugriff über <NODE_IP>:30100
│   ├── 00-namespace.yaml
│   ├── 10-mongo-secret.yaml
│   ├── 11-mongo-config.yaml
│   ├── 20-mongo.yaml          # Deployment + Service (ClusterIP)
│   └── 30-webapp.yaml         # Deployment + Service (NodePort)
└── ingress/                   # Variante 2: Zugriff über http://demo.<IP>.nip.io
    ├── 31-webapp-service.yaml # Service wird ClusterIP
    └── 40-webapp-ingress.yaml
```

Die Dateien sind nummeriert, weil `kubectl apply -f <ordner>` sie alphabetisch verarbeitet. Der Namespace entsteht so vor den anderen Ressourcen.

## Verwendung

```bash
# Variante 1: NodePort
kubectl apply -f manifests/nodeport/ --dry-run=server
kubectl apply -f manifests/nodeport/
kubectl get all -n demo
# Aufruf: http://<NODE_IP>:30100

# Variante 2: Ingress (Ingress Controller muss aktiv sein, bei MicroK8s: microk8s enable ingress)
kubectl apply -f manifests/ingress/
kubectl get svc,ingress -n demo
# Aufruf: http://demo.<MASTER_PUBLIC_IP>.nip.io
```

> **Vor Variante 2:** In `manifests/ingress/40-webapp-ingress.yaml` die Beispiel-IP `203.0.113.10` durch die Public IP des Master Nodes ersetzen. Die `ingressClassName` mit `kubectl get ingressclass` prüfen (MicroK8s: `public`).

## Hinweis

Das Secret enthält Zugangsdaten im Klartext. Das ist nur für den Unterricht so gewählt. In echten Projekten gehören Zugangsdaten nicht ins Git (Alternativen: Sealed Secrets, External Secrets Operator, Vault).
