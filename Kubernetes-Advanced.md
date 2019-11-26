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
- Check secrets via `kubectl get secrets`

#### Manually

- Can be made in json/yml format and then create the object (specifying `kind: Secret`)
- The file will contain data which is stored in base64 format
  - You may choose to use stringData which allows non-base64 strings. This will then be encoded when the Secret is created

`kubectl apply -f ./secret.yml`

#### From a generator

- Use Kustomize, a k8s tool

### Decoding a secret

`kubectl get secret <secretName>`

- Then convert from base64

### Edit a secret

`kubectl edit secret <secretName>`

### Using secrets as files from a pod

1. Create a secret or use an existing one (multiple pods can reference the same secrets)
2. Add a volume under pod definition with `.spec.volumes[].secret.secretName = <secretName>`
3. Specify the containers that need to secret and the directory name where the secrets are to appear
4. Modify the image so the program looks for the files in that directory

### Specifications

Can specify:  
- The path in which to store the secrets
- permissions, if none specified it will have `0644`

### Secrets as Env variables

1. Create the secret
2. Modify pod definition to add an env variable using secretKeyRef to store the name and key
3. Modify image to look for the values in specified env variables

### imagePullSecrets

- pass a secret that contains a Docker image registry password to the kubelet so it can pull a private image on behalf of your pod

## Config maps

## Volumes

## Paramaterize

## Templating

## Why Kubernetes