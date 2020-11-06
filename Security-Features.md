**Encryption method**

This program uses 256-bit (32 byte) AES encryption. Each key is 32 characters long but will appear much bigger in the `key.aes` file because it is encrypted using the public key for this program.

**Secure-erase of local variable**

When the user is prompted to `press enter to exit to main and erase all local variables` this means that all the local variables (found below) are all erased to a value of `""` (blank). This adds an extra layer of security so outside programs can't easily look into the memory address of this program and grab the key from there.

**`key.aes` file encryption**

As of version 1.2, the key is encrypted in the `key.aes` file using a public key. This means that the key is not stored in plaintext in the `key.aes` file but instead requires the public key found in the program to unlock it. Currently, the public key is ||5qSW6IMKejDeXqFRxHtWZqV6eaqPura7klInzwxjgtk=||.

**List of local variables erased in the secure-erase process:**
```
- key
- keyFromFile
- encryptedText
- encodedText
- textToEncrypt
- answer
- fileToEncrypt
- filetoEncryptEndless (defunct)
- fileEncryptor
- encryptedFileText
- fileToDecrypt
- filetoDecryptEndless (defunct)
- finalFile
- fileDecryptor
- displayKey
- decryptedFileText
- decryptedText
- textToDecrypt
```