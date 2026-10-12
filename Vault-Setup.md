## Install the vault CLI

```bash
brew tap hashicorp/tap
brew install vault
```

## Setup your environment 

```bash
export VAULT_ADDR=https://vault.dsrd.libraries.psu.edu:8200
```

## Login to vault

```bash
vault login -method oidc
```

If your username is not your penn state access id, you'll have to specify that on the CLI, too 

```bash    
vault login -method oidc username=abc123
```

