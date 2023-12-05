# **Qu’est-ce que Argo CD** ?
Argo CD est un outil de livraison continue GitOps déclaratif pour Kubernetes. Nous avons décider de le déployer sur le cluster-adm afin de permettre aux équipes de gérer le cycle de vie de leur applications.

# Installation Argo CD

Il y a 3 méthodes d'installer argocd sur rancher

1. Par manifest etvoici les commande : 

kubectl create namespace argocdkubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

⛽ Les manifestes d'installation disponible sur : config/Argocd/manifest-install.yaml

⚠Les manifestes d’installation incluent des ressources qui référencent l’espace de noms. Si vous installez Argo CD dans un autre Espace de noms. Assurez-vous ensuite de mettre à jour la référence de l’espace de noms.ClusterRoleBinding argocd

1. Par interface rancher
![image](https://github.com/Franck47/Argo_CD/assets/75793824/f683eb91-783e-4aca-9317-818261c851d9)






