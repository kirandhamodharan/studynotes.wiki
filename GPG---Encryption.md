# Encryption
## Symmetric and Asymmetric Encryption
* Symmetric - one key is used for encryption and decryption
* Asymmetric - 2 keys are used. Public key (shared with all) is used to encrypt and private key is used to decrypt
# GPG Commands
### Generate Key
`gpg --full-generate-key`
### List all keys 
`gpg --list-keys`
### Export public key
* This is to be shared with others
* Needed to encrypt file / data
* `gpg --output <file>.pub --export <email id or key>`
### Import a public key
* Import your team / friend's key with whom you want to share data
* `gpg --import kiran.pub`
### Encrypt a file
`gpg --output <Output encrypted file> --recipient <Email or Id> --encrypt <File to be encrypted>`
### Decrypt a file
`gpg --output <decrypted file output> --decrypt <encrypted file - to be decrypted>`