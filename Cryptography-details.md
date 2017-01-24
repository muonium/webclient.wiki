# Crypto
## Key derivation
- pbkdf2

## Encryption/Decryption and authentification
- mode GCM

## Bits
- 256 only

## Tag length (authentication data) 
- 128 only

# Process
## Registration
- The passphrase is defined by the user
- A random string is generated, let's call it CEK
- The CEK is encrypted under the passphrase
- The CEK is stored in the database

![](https://img1.lght.pics/669fedc86128407faa4de81132ef92c0.png)

## Connection
- The user types his passphrase
- Get the CEK
- Try to decrypt the CEK under the passphrase
- if fail --> bad passphrase
- if success --> store it locally

![](https://img.lght.pics/bdbd87c31df7d304f393b8d1f3300838.png)

## Encryption & Decryption

![](https://img.lght.pics/d5cb1b18e394178e6d691ca752d5911d.png)

### Key derivation

- Check if the CEK is stored locally (if not, log out the user)
- Generate the authentication data on 128 bits
- Generate the salt on 32 bits
- Proceed to a key derivation under PBKDF2 with the CEK and the salt (strengthen by a factor of 2000 and 256 bits key size)

### Encryption process

- Generate the initialization vector on 128 bits for every chunks
- Use GCM, encrypt the chunk
- Encapsulate the auth' data + salt + initialization vector + encrypted content (=chunk)

### Decryption

![](https://img1.lght.pics/fffb6f316b9d4b8fa84ab0206fa32dfd.png)

- Do the inverse processs

## "Passphrase" change
- Check if the CEK is stored locally (if not, log out the user)
- Encrypt the CEK under the new re-defined typed by the user
- Send the CEK to the servers to store it in the database

![](https://img.lght.pics/0be011e8ad1bd01d912b11f4a702c13b.png)

## Reset the CEK and the passphrase
- Delete all the files and folders of the user
- Generate a new CEK
- Encrypt the CEK under the passphrase
- Send the CEK to the servers to store it in the database