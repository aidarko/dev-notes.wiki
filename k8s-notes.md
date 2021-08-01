## Vital

Get pods:
```bash
kubectl --context <context> -n <namespace> get pods
```
Describe:
```bash
kubectl --context <context> -n <namespace> describe pod <pod-name>
```
Bash
```bash
kubectl --context <context> -n <namespace> exec -it <pod-name> -- /bin/bash
```
Bash container
```bash
kubectl --context <context> -n <namespace> exec -it <pod-name> -c <container> -- /bin/bash
```
Logs
```bash
kubectl --context <context> -n <namespace> logs <pod-name>
```
Events
```bash
kubectl --context <context> -n <namespace> get events --sort-by=.metadata.creationTimestamp | grep <pod-name>
```
Crashloops: https://managedkube.com/kubernetes/pod/failure/crashloopbackoff/k8sbot/troubleshooting/2019/02/12/pod-failure-crashloopbackoff.html

Config map
```bash
kubectl --context <context> -n <namespace> describe cm <cm-name>
```
Rollout restart deployment
```bash
kubectl --context <context> -n <namespace> rollout restart deployment <d-name>
```
## Additional
Watch pods:
```bash
watch -n 5 'kubectl --context <context> -n <namespace> get pods | grep netacea'
```

Install "ps aux"
```bash
apt-get update && apt-get install -y procps
```

Printenv:
```bash
kubectl --context <context> -n <namespace> exec <pod-name> -- printenv >> env_vars.txt
```
Secret
```bash
kubectl get secret --context <context> -n <namespace> my_name -o jsonpath="{.data.my_object}" | base64 --decode ; echo
```

Spin NodeJs temporarily:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nodejs
spec:
  containers:
  - name: nodejs
    image: node:10
    # Just spin & wait forever
    command: [ "/bin/bash", "-c", "--" ]
    args: [ "while true; do sleep 30; done;" ]
```
`kubectl --context <context> -n <namespace> apply -f nodejs_test`