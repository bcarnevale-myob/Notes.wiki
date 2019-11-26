## Secrets

- object that contains a small amount of sensitive data
- users and system may create secrets
- To use a secret, the pod needs to reference the secret
  - As files in a volume mounted on one or more of its containers
  - Used by kubelet when pulling images for the pod

### Creating your own secret

#### Using kubectl

- From files `./username.txt` and `./password.txt` on your local machine

`kubectl create secret generic db-user-pass --from-file=./username.txt --from-file=./password.txt`

 - This will package the files into a Secret and create the object on the Apiserver

## Config maps

## Volumes

## Paramaterize

## Templating