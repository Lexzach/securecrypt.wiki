**How to generate a key**

SecureCrypt uses a secure and offline method to generate keys. To generate a key, open up the software and type `g` on your keyboard, and press enter. The software will now automatically generate a 32-byte AES key. Below are the options that will be requested upon generating a key.

**Display key**

The software will ask if you would like to display the key it has generated. As of version 1.2, this is very important because the key is now encrypted in the `key.aes` file and will not be easily extractable.

**Write to file**

The software will ask if you want the software to generate a key file to place the key in. The file will be called `key.aes`. The software will also prompt you if a key file is already present in the program's directory and will require the user to type `confirm` to confirm overwriting of the old key.