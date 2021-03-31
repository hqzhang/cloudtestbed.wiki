# ArgoCD
```
1. Installation
1) install argocd
  kubectl create namespace argocd; 
  kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml;
  kubectl apply -f https://github.com/bitnami-labs/sealed-secrets/releases/download/v0.15.0/controller.yaml;
  kubectl port-forward svc/argocd-server -n argocd 8080:443

2) login argocd
   argocd login localhost:8080  --username admin --password argocd-server-69678b4f65-ktktq

3) create sealed secret
  kubectl -n default create secret generic mysecret --dry-run=client --from-literal foo=bar --output json |\
          kubeseal --scope cluster > sealsect.json
  or cat secret.yaml | kubeseal --cert cert.crt --scope cluster-wide > sealsecret

4) apply sealed secret
   kubectl apply -f sealsect.json
   kubectl get secret

5) create argocd project
   argocd proj create myproject --dest https://kubernetes.default.svc,mynamespace \
                                --src https://github.com/argoproj/argocd-example-apps.git

6) create an application
  argocd app create guestbook \
       --repo https://github.com/argoproj/argocd-example-apps.git \
       --path guestbook \
       --dest-server https://kubernetes.default.svc \
       --dest-namespace default

6) create and deploy apps by yaml
   kubectl apply -n argocd -f ./argo/argo-cd/app.yaml
   kubectl delete -n argocd -f ./argo/argo-cd/app.yaml
cat << EOF > app.yaml
  apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: myproject
  namespace: argocd
  finalizers:
  - resources-finalizer.argocd.argoproj.io
spec:
  destination:
    namespace: myproject
    server: https://kubernetes.default.svc
  project: myproject
  source:
    path: guestbook
    repoURL: https://github.com/argoproj/argocd-example-apps.git
    targetRevision: master
EOF
7) get password for argo cd  id=admin
  kubectl get pods -n argocd -l app.kubernetes.io/name=argocd-server -o name | cut -d'/' -f 2
  argocd-server-547d9bb879-xxxxx

8) deploy app
  argocd app get guestbook
  argocd app sync guestbook

9) undeploy app
  argocd app delete guestbook
  kubectl delete app APPNAME
```