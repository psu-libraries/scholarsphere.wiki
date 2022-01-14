## Install the vault CLI 
    brew install vault 

## Setup your environment 
    export VAULT_ADDR=https://vault.dsrd.libraries.psu.edu:8200

## Login to vault

    vault login -method oidc

If your username is not your penn state access id, you'll have to specify that on the CLI, too 
    
    vault login -method oidc username=abc123


