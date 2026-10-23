ScholarSphere uses hashicorp's vault tool to store sensitive information, on app startup, the deployment picks up values from the vault, and injects them into the containers environment.

## Set Up Vault

### Install the vault CLI

```bash
brew tap hashicorp/tap
brew install vault
```

### Setup your environment 

```bash
export VAULT_ADDR=https://vault.dsrd.libraries.psu.edu:8200
```

or so you don't have to execute the above command every time you open your terminal:

```bash
echo 'export VAULT_ADDR=https://vault.dsrd.libraries.psu.edu:8200' >> ~/.zprofile
```

### Login to vault

```bash
vault login -method oidc
```

If your username is not your penn state access id, you'll have to specify that on the CLI, too 

```bash    
vault login -method oidc username=abc123
```

---

## Using Vault

### Getting environments secrets

    vault kv get secret/app/scholarsphere/prod 

### Getting a field from a secret. this is useful for pipe lining

    vault kv get -field=DATACITE_ENDPOINT secret/app/scholarsphere/prod

    vault kv get -field=DATACITE_ENDPOINT secret/app/scholarsphere/prod | pbcopy 

### Adding a new secret

    vault kv patch secret/app/scholarsphere/prod FOO=bar


after adding a secret, you'll need to rollout any deployments that need it 


    kubectl rollout restart deployment/scholarsphere
    kubectl rollout restart deployment/scholarsphere-sidekiq

 