## Install the vault CLI

```bash
brew tap hashicorp/tap
brew install vault
```

## Setup your environment 

```bash
export VAULT_ADDR=https://vault.dsrd.libraries.psu.edu:8200
```

or so you don't have to execute the above command every time you open your terminal:

```bash
echo 'export VAULT_ADDR=https://vault.dsrd.libraries.psu.edu:8200' >> ~/.zprofile
```

## Login to vault

```bash
vault login -method oidc
```

If your username is not your penn state access id, you'll have to specify that on the CLI, too 

```bash    
vault login -method oidc username=abc123
```

