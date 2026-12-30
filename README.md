# Kubernetes node and pod alerts to Slack

Sends **NodeDown** and **PodDown** alerts from an EKS cluster to Slack and shows them, with their namespace, in Grafana.

## Workflow

```mermaid
flowchart TD
    A[Node or pod fails] --> B[kube-state-metrics reports status]
    B --> C[Prometheus checks alert rules]
    C -->|true for 1 minute| D[Alertmanager]
    D --> E[Slack channel]
    C --> F[Grafana dashboard]
```

| Namespace | Used for |
|---|---|
| `observability` | Prometheus, Alertmanager, Grafana, webhook secret |
| `alert-demo` | Test pods |

## Files

| File | Purpose |
|---|---|
| `helm/alerting-values.yaml` | Alert rules and Slack routing |
| `dashboard/alerts-dashboard.yaml` | Grafana dashboard |
| `tests/` | Test namespace and failing pods |

## 1. Create the Slack webhook

1. In Slack, create the channel `#k8s-alerts`.
2. Open https://api.slack.com/apps and choose **Create New App > From scratch**.
3. Name it `k8s-alerts` and select your workspace.
4. Open **Incoming Webhooks** and switch it **On**.
5. Click **Add New Webhook**, pick `#k8s-alerts` and allow.
6. Copy the webhook URL. **Never commit it to Git or share it.**

## 2. Prepare CloudShell

Needs a running EKS cluster. Repeat this section in every new CloudShell session.

```bash
aws eks update-kubeconfig --region ap-southeast-2 --name observability-cluster
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
```

Get the files (replace the two placeholders):

```bash
git clone https://github.com/<your-username>/<your-repo>.git alerts
cd alerts
```

## 3. Store the webhook

```bash
kubectl create namespace observability --dry-run=client -o yaml | kubectl apply -f -
```

Run this line alone, paste the URL (it stays hidden) and press Enter:

```bash
read -s -p "Webhook URL: " HOOK; echo
```

```bash
kubectl create secret generic slack-webhook -n observability \
  --from-literal=url="$HOOK" --dry-run=client -o yaml | kubectl apply -f -
```

Check that Slack accepts it (a message should appear):

```bash
curl -X POST -H 'Content-type: application/json' \
  --data '{"text":"Webhook test from CloudShell"}' "$HOOK"
```

## 4. Deploy the alerts and dashboard

```bash
helm upgrade --install prometheus prometheus-community/kube-prometheus-stack \
  -n observability -f helm/alerting-values.yaml
kubectl apply -f dashboard/alerts-dashboard.yaml
kubectl get pods -n observability
```

Wait until all pods are `Running`.

## 5. Test the Alertmanager to Slack path

This pushes a fake alert, without breaking anything.

```bash
kubectl port-forward -n observability svc/prometheus-kube-prometheus-alertmanager 9093:9093 >/dev/null &
sleep 5
curl -X POST http://localhost:9093/api/v2/alerts -H 'Content-Type: application/json' \
  -d '[{"labels":{"alertname":"PodDown","namespace":"alert-demo","pod":"fake-pod"},"annotations":{"summary":"Manual test alert"}}]'
kill %1
```

Slack shows **FIRING** within about a minute, and **RESOLVED** about 5 minutes later.
The fake alert does not appear in the Grafana dashboard, because it skips Prometheus.

## 6. Test a real pod alert

```bash
kubectl apply -f tests/namespace.yaml
kubectl apply -f tests/broken-pod.yaml
kubectl apply -f tests/crash-pod.yaml
kubectl get pods -n alert-demo
```

Wait 2 to 4 minutes for Slack. After your screenshots:

```bash
kubectl delete -f tests/broken-pod.yaml -f tests/crash-pod.yaml
```

The **RESOLVED** message can take about 5 minutes.

## 7. Test the node alert

**This really breaks one node.** Use a practice cluster with at least 2 nodes. Apps on that node are disrupted.

See which nodes run the monitoring pods:

```bash
kubectl get pods -n observability -o wide
kubectl get nodes
```

Pick a node that runs **no** Prometheus, Alertmanager or kube-state-metrics pod:

```bash
NODE=<node-name>
ID=$(kubectl get node $NODE -o jsonpath='{.spec.providerID}' | awk -F/ '{print $NF}')
echo $ID
kubectl debug node/$NODE -n default -it --image=ubuntu --profile=sysadmin -- \
  chroot /host systemctl stop kubelet
```

The terminal may hang; press `Ctrl+C`. Then:

```bash
kubectl get nodes -w
```

The node becomes `NotReady` and Slack alerts after about 2 minutes.

Recover by terminating the instance. The node group creates a replacement:

```bash
aws ec2 terminate-instances --region ap-southeast-2 --instance-ids $ID
kubectl get pods -n default
```

Delete the leftover `node-debugger-...` pod with `kubectl delete pod <name> -n default`.

## 8. View in Grafana

```bash
kubectl get svc prometheus-grafana -n observability
```

Open **Dashboards > Slack Alerts Overview** and choose a namespace. NodeDown has no namespace, so view it with **All**.

If Grafana is still `ClusterIP`, expose it to your IP only:

```bash
kubectl patch svc prometheus-grafana -n observability \
  -p '{"spec":{"type":"LoadBalancer","loadBalancerSourceRanges":["YOUR_IP/32"]}}'
kubectl get secret prometheus-grafana -n observability -o jsonpath="{.data.admin-password}" | base64 -d; echo
```

## Troubleshooting

```bash
kubectl logs -n observability alertmanager-prometheus-kube-prometheus-alertmanager-0 -c alertmanager --tail=30
kubectl get prometheusrule -n observability | grep slack-alerts
kubectl get secret slack-webhook -n observability
```

| Problem | Likely cause |
|---|---|
| `helm: command not found` | New session, repeat section 2 |
| Section 3 test fails | Webhook URL is wrong |
| Alertmanager pod not starting | Secret `slack-webhook` is missing |
| No real alerts | Rule not loaded, or wait a few more minutes |
| Pods `Pending` | Nodes are full |

## Clean up

```bash
kubectl delete namespace alert-demo
```
