//Encrypt using a key file [Symmetric]
`openssl enc -in data.txt -out data.txt.enc -e -aes256 -k app.key`

//Decrypt
`openssl enc -in data.txt.enc -out data_decrypted.txt -d -aes256 -k app.key`

//DER to PEM format - Public key
`openssl rsa -inform DER -outform PEM -pubin -in pubkey1.pub -out pubkey1.pem`

//DER to PEM format - Private key
`openssl rsa -inform DER -outform PEM -in prikey1.key -out prikey1.pem `

//View public key (pem format)
`openssl rsa -in pubkey1.pem -pubin -text -noout `

//View private key (pem format)
`openssl rsa -in prikey1.pem -text -noout`

//Encrypt using public key
`openssl rsautl -encrypt -inkey pubkey1.pem -pubin -in data.txt -out data.txt.enc `

//Decrypt using private Ket
`openssl rsautl -decrypt -inkey prikey1.pem -in data.txt.enc`