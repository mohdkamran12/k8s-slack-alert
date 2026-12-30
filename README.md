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

Get the files (use `git pull` inside `alerts` if it already exists):

```bash
git clone https://github.com/mohdkamran12/k8s-slack-alert.git alerts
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

### If Grafana was already exposed with `kubectl patch`

The plain upgrade fails with `LoadBalancerSourceRanges: Forbidden`. Use this instead, with your current public IP:

```bash
IP=YOUR_IP
helm upgrade --install prometheus prometheus-community/kube-prometheus-stack \
  -n observability -f helm/alerting-values.yaml \
  --set grafana.service.type=LoadBalancer \
  --set "grafana.service.loadBalancerSourceRanges={$IP/32}"
```

### Remove an older alert rule

An earlier `my-alerts` rule causes duplicate alerts:

```bash
kubectl delete prometheusrule prometheus-kube-prometheus-my-alerts \
  -n observability --ignore-not-found
kubectl get prometheusrule -n observability | grep -E "my-alerts|slack-alerts"
```

Only `slack-alerts` should be listed.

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

**This really breaks one node.** Take your other screenshots first. Apps on that node are disrupted.

### 7.1 Check the nodes

All nodes should be `Ready`, and there must be at least 2.

```bash
kubectl get nodes
kubectl get pods -n observability -o wide
```

### 7.2 Pick a safe node

This picks a node without Prometheus, Alertmanager or kube-state-metrics:

```bash
BUSY=$(kubectl get pods -n observability -o jsonpath='{range .items[*]}{.metadata.name}{" "}{.spec.nodeName}{"\n"}{end}' \
  | grep -E '^(alertmanager-|prometheus-prometheus-kube|prometheus-kube-state)' | awk '{print $2}')
NODE=$(kubectl get nodes -o name | sed 's|node/||' | grep -vxF "$BUSY" | head -1)
ID=$(kubectl get node "$NODE" -o jsonpath='{.spec.providerID}' | awk -F/ '{print $NF}')
echo "Node: $NODE  Instance: $ID"
```

If `Node:` is empty, stop: every node runs a monitoring pod.
Write down the instance ID in case CloudShell restarts.

### 7.3 Stop the node agent

```bash
kubectl debug node/$NODE -n default -it --image=ubuntu --profile=sysadmin -- \
  chroot /host systemctl stop kubelet
```

The terminal may hang; press `Ctrl+C`.

### 7.4 Watch the alert

```bash
kubectl get nodes -w
```

After the node shows `NotReady`, press `Ctrl+C` and wait about 2 minutes.

- **Slack:** `[FIRING] NodeDown`, `Node <name> is down`
- **Grafana:** **Slack Alerts Overview** with namespace **All** shows **Nodes not ready: 1**

Take both screenshots. `PodDown` alerts for the debug pod are normal here.

### 7.5 Recover

```bash
aws ec2 terminate-instances --region ap-southeast-2 --instance-ids $ID
kubectl get nodes -w
```

The node group creates a replacement in a few minutes. Press `Ctrl+C` when all nodes are `Ready`.
Slack then shows `[RESOLVED] NodeDown`.

```bash
kubectl get pods -n default
kubectl delete pod <node-debugger-pod-name> -n default
kubectl get pods -A | grep -v Running
```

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
