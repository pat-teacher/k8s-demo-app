# k8s-demo-app

Demo-Anwendung (Node.js-Webapp + MongoDB) für den Einstieg in Kubernetes, Helm und Argo CD (DevOps, Tag 19 und 20).

## Aufbau

```
argocd/
├── application-demo-app.yaml  # Tag 20: Chart via Argo CD (Auto-Sync, Prune, Self-Heal)
└── application-manifests.yaml # Alternative ohne Helm: manifests/nodeport, manueller Sync
charts/
└── demo-app/                  # Tag 19, Block 4: Helm-Chart für beide Varianten
    ├── Chart.yaml
    ├── values.yaml            # Standard: NodePort
    ├── values-ingress.yaml    # Überschreibungen für Ingress
    └── templates/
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
kubectl apply -f manifests/nodeport/00-namespace.yaml      # zuerst: ein Dry-Run speichert den Namespace nicht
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

### Helm (Tag 19, Block 4)

Vorher die manuell erstellten Ressourcen entfernen: `kubectl delete namespace demo`.

```bash
helm lint charts/demo-app
helm template demo-app charts/demo-app -n demo
helm install demo-app charts/demo-app -n demo --create-namespace          # Revision 1: NodePort
helm upgrade demo-app charts/demo-app -n demo --set webapp.replicas=3     # Revision 2
helm upgrade demo-app charts/demo-app -n demo -f charts/demo-app/values-ingress.yaml   # Revision 3: Ingress
helm history demo-app -n demo
helm rollback demo-app 1 -n demo
```

Bei MicroK8s zuerst die Snap-Aliase einrichten (`sudo snap alias microk8s.kubectl kubectl`, `sudo snap alias microk8s.helm3 helm`) oder `microk8s helm3` statt `helm` verwenden. Die Public IP auch in `values.yaml` und `values-ingress.yaml` (`ingress.host`) eintragen.

### Argo CD (Tag 20)

Vorher das Helm-Release entfernen: `helm uninstall demo-app -n demo`.

```bash
kubectl apply -f argocd/application-demo-app.yaml
kubectl get applications -n argocd
```

`application-demo-app.yaml` ist der Endstand mit Auto-Sync, Prune und Self-Heal. Für die Demos der einzelnen Blöcke die `syncPolicy` schrittweise ausbauen:

| Block | `syncPolicy` |
|---|---|
| 2 | nur `syncOptions: [CreateNamespace=true]`, Sync per Klick im UI |
| 3 | zusätzlich `automated: { prune: true }` |
| 4 | zusätzlich `selfHeal: true` |

Nie beide Applications gleichzeitig auf den Namespace `demo` anwenden.

## Hinweis

Das Secret enthält Zugangsdaten im Klartext. Das ist nur für den Unterricht so gewählt. In echten Projekten gehören Zugangsdaten nicht ins Git (Alternativen: Sealed Secrets, External Secrets Operator, Vault).
