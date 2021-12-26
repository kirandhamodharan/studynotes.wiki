## Symmetric Encryption
### Generate a Symmetric Key
1. Using **AWS KMS**    
`export AWS_KMS_KEY_ID=999a999a-999b-999c-999d-999a999b999c`    
`aws kms generate-data-key --key-id $AWS_KMS_KEY_ID --number-of-bytes 256 --output text | awk '{print $3}' | base64 -d > mySymmetric.key`

2. `openssl rand 256 > mySymmetric.key`. 


### Encryption / Decryption
Encrypt.  
`openssl enc -in data.txt -out data.txt.enc -e -aes256 -k app.key`

Decrypt.  
`openssl enc -in data.txt.enc -out data_decrypted.txt -d -aes256 -k app.key`

## Asymmetric Encryption
1. Using **openssl**    
Step 1: Generate a private key   
`openssl genpkey -algorithm RSA -out myPrivateKey.pem -pkeyopt rsa_keygen_bits:2048`   
Step 2: Generate the public key for the above private key    
`openssl rsa -pubout -in myPrivateKey.pem -out myPublicKey.pem`    
2. Using **AWS KMS**    
`export AWS_KMS_KEY_ID=999a999a-999b-999c-999d-999a999b999c`    
`aws kms generate-data-key-pair --key-id $AWS_KMS_KEY_ID --key-pair-spec RSA_2048`    

**To extract to pem files**    
`export AWS_KMS_KEY_ID=999a999a-999b-999c-999d-999a999b999c`    
`aws kms generate-data-key-pair --key-id $AWS_KMS_KEY_ID --key-pair-spec RSA_2048 --output text > tempKeyDetails`    
`awk '{print $4 }' tempKeyDetails | base64 -d > aSymmetricPvt.key`    
`openssl rsa -inform DER -outform PEM -in aSymmetricPvt.key -out aSymmetricPvt.key.pem`    
`awk '{print $5 }' tempKeyDetails | base64 -d > aSymmetric.pub`     
`openssl rsa -inform DER -outform PEM -in aSymmetric.pub -pubin -out aSymmetric.pub.pem`     
`rm tempKeyDetails aSymmetricPvt.key aSymmetric.pub`     
## Convert formats and other _openssl_ commands
### DER to PEM format - Public key   
`openssl rsa -inform DER -outform PEM -pubin -in pubkey1.pub -out pubkey1.pem`

### DER to PEM format - Private key   
`openssl rsa -inform DER -outform PEM -in prikey1.key -out prikey1.pem `

### View public key (pem format)   
`openssl rsa -in pubkey1.pem -pubin -text -noout `

### View private key (pem format)   
`openssl rsa -in prikey1.pem -text -noout`

### Encrypt using public key   
`openssl rsautl -encrypt -inkey pubkey1.pem -pubin -in data.txt -out data.txt.enc `

### Decrypt using private Key   
`openssl rsautl -decrypt -inkey prikey1.pem -in data.txt.enc`