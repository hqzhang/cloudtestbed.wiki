
# Argocd Installation
```
1) kubectl create namespace argocd;
   kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

2) cli client
brew install argocd

3) port expose
 kubectl patch svc argocd-server -n argocd -p '{"spec": {"type": "NodePort"}}' //access localhost:30845
 Or kubectl port-forward svc/argocd-server -n argocd 8080:443.                 //access localhost:8080
 Or using impress

kubectl get pod argocd-server-69678b4f65-86tgx -n argocd --template='{{(index (index .spec.containers 0).ports 0).containerPort}}{{"\n"}}'

4) password for argo cd  id=admin
kubectl get pods -n argocd -l app.kubernetes.io/name=argocd-server -o name | cut -d'/' -f 2

argocd-server-547d9bb879-kbnvl

5)argocd login localhost:8080  --username admin --password argocd-server-69678b4f65-ftpsf

6)install sealedSecret
 apply -f https://github.com/bitnami-labs/sealed-secrets/releases/download/v0.15.0/controller.yaml

```
# Argocd Usage
0) create secret
   i) nornal secret
      kc -n default create secret generic my secret -dry-run=client --from-liberal foo=bar --output json
      Get YmFyCg==
      Decode echo YmFyCg== | base64 -D

   ii)sealed Secret
      kubectl -n default create secret generic mysecret --dry-run=client --from-literal foo=bar --output json |kubeseal > sealsect.json

   iii)apply it
       kubectl apply -f sealsect.json

   iv)check it
    kubectl get secret mysecret -o jsonpath='{.data.foo}'

1)create an template
  argocd app create guestbook --repo https://github.com/argoproj/argocd-example-apps.git --path \
        guestbook --dest-server https://kubernetes.default.svc --dest-namespace default

2)deploy app
  argocd app get guestbook
  argocd app sync guestbook

3)undeploy app
  argocd app delete guestbook
  kubectl delete app APPNAME

```