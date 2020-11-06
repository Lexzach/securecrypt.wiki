**Basic Troubleshooting**

`Fatal Error: No key detected.`

This error occurs when your encryption key file (`key.aes`) isn't found in the same directory as the program. If you are encrypting something, the program will prompt you if you would like to generate a new key. If you are decrypting, the program will close.

`Fatal Error: File provided does not exist.`

This error occurs when the file entered by the user does not exist or isn't in the same directory as the program. For instance, if you have a file called `personal.png` and you enter `pwrsonal.png`, assuming there is no file called `pwrsonal.png` in the same directory as the program, the program would throw this error. If this error occurs, the program will close and will have to be reopened.

`Fatal Error: Invalid key!`

This error occurs when the user attempts to use a `key.aes` file that has a 32-bit key that was not used to encrypt the file/text they are trying to decrypt. If you have lost the `key.aes` file for your encrypted item, it **cannot** be recovered.