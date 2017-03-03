SSL Authentication using public/private key certificate

1. In user's home directory create .ssh folder if it does not exist.
1. In .ssh folder create authorized_keys file and place your public key inside
1. chmod 700 ~/.ssh
1. chmod 600 ~/.ssh/authorized_keys
1. you should now be able to ssh to the server specifying your private key as the identity file.