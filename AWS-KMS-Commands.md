
1. SYMMETRIC KEY
========================
KEY_ID=###########
aws kms generate-data-key --key-id $KEY_ID --key-spec AES_256

aws kms encrypt --key-id $KEY_ID --plaintext "" 
## AWS KMS supports only sending data up to 4 KB to be encrypted directly. So, use generate key (using generate-data-key) and use that key externally

CIPHER_TEXT=AAAA
aws kms decrypt --ciphertext-blob $CIPHER_TEXT

aws kms generate-data-key-pair --key-id $KEY_ID --key-pair-spec RSA_2048. 

1. ASYMMETRIC KEY. 
========================
KEY_ID=###########
aws kms get-public-key --key-id $KEY_ID

ASYMMETRIC_PUBLIC_KEY=AAAA==. 
echo $ASYMMETRIC_PUBLIC_KEY | base64 -d > asymmetric-public.key