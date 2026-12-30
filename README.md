#  steps: 
create iam user
user need clster access .create polict to describe eks
we integrate with iam user and k8 role


first create role in k8
next we do role binding in k8
next we create iam user ex: suresh and also create role : roboshop-rainee and attche policy
iam user creation :

go to iam ->create user -<give name >->add to group select->create user

create policy:
click on policy->click on serice and select eks ->select read->describer clsyer sletct->add arn->go to clsuetr copy cluster arn give region name  and click on next

give policy name ->RoboshopEKSDescribe

add policy to user suresh

create one ec2 instance login that server for suersh server
create credentials for suresh to login server and check clster describe
user ->suresh

error: i forgot to mention name space in rolebinding then i getting erorr not create rolebindhing 

suresh want to auth to 

suresh need authenticate with k8 eks this ths intergare 

* kubectl get configmap aws-auth -n kube-system -o yaml 

   apiVersion: v1
data:
  mapRoles: |
    - rolearn: arn:aws:iam::547520640015:role/eksctl-roboshop-nodegroup-roboshop-NodeInstanceRole-hXMKCdsp6wIe
      groups:
      - system:bootstrappers
      - system:nodes
      username: system:node:{{EC2PrivateDNSName}}
kind: ConfigMap
metadata:
  creationTimestamp: "2026-07-18T09:04:08Z"
  name: aws-auth
  namespace: kube-system
  resourceVersion: "1124"
  uid: bf2d4aaa-3190-4c0a-8858-6c130b999642

this add to aws-auth.yaml 

edit aws auth configmap take map users and copy to aws-auth.yaml 
edit yhat file we add mapusers olny and remove system master and add roboshop tarinee 
and add suresh user arn 
aws-auth.yaml apply atfter check this 

kubectl get configmap aws-auth -n kube-system -o yaml
* install kubectl in suresh server 
* chmod +x kubectl
* sudo cp kubectl /usr/local/bin/kubectl
* aws eks update-kubeconfig --region us-east-1 --name roboshop
 it downloads the EKS cluster information from AWS and creates/updates the Kubernetes configuration file (~/.kube/config).

 It stores:

Cluster endpoint (API server URL)
Cluster certificate
Cluster name
Authentication method

Without this file, kubectl doesn't know:

Which cluster to connect to.
How to authenticate.
Where the Kubernetes API server is.

when you run kubectl 
Before connecting to Kubernetes, run the AWS CLI to generate an authentication token."

* aws sts get-caller-identity 

* user suresh now autenticate with clsuter robshop 
cat /home/ec2-user/.kube/config

here we obsreve when we send kubectl then check token clsuer name doing authentiaction 

now user add to eks system 


suresh give olny eksdecribe permission but how to access pods deployments 

clusterrole pv 
role pvc 

# service account: 

service accoumt non human account like user account 
service account for pod and application this for k8 objects 
service account by deauly created when name space created 
defaukt service account no permissions  

# steps to createservice account:
1. create oidc provider 
2. create policy and attch permission 
## OIDC provider
trust and authecation provider

REGION_CODE=us-east-1
CLUSTER_NAME=roboshop
ACC_ID=547520640015 

```
eksctl utils associate-iam-oidc-provider \
    --region $REGION_CODE \
    --cluster $CLUSTER_NAME \
    --approve

create one sercete 
aws secrete manger 
* crete policy : 
serice->select secrete manager->give read ->get sercret value ->test->seletct secrete arn in created apsswird->next->give policy name ->create polict then clink on  

---
 eksctl create iamserviceaccount \
  --cluster=$CLUSTER_NAME  \
  --namespace=roboshop \
  --name=roboshop-mysql-secrete-reader \                                     ->policy name 
  --attach-policy-arn=arn:aws:iam::547520640015:policy/RoboShopMySQLSecreteReader \   ->secrete arn 
  --override-existing-serviceaccounts \
  --region $REGION_CODE \
  --approve 

  eksctl create iamserviceaccount \
  --cluster=roboshop \
  --namespace=roboshop \
  --name=roboshop-mysql-secrete-reader \   # service account name 
  --attach-policy-arn=arn:aws:iam::547520640015:policy/RoboShopMySQLSecreteReader \
  --override-existing-serviceaccounts \
  --region=us-east-1 \
  --approve

->eksctl create service account and create one role that role attach with service account 

-> this command create iam role and service account and integrate them 
-> HERe we add policy policy to service account to read secrets from aws secrete manager 
kubectl get sa roboshop-mysql-secrete-reader -n roboshop -o yaml ->this create from yaml file 
service account created also role 

# aws cli secrete get secrete value 
* aws secretsmanager get-secret-value \
    --secret-id MyTestSecret

create pod and run aws-cli command inside pod and define service account inside pod 