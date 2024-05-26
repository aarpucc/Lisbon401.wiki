#challenge class 06
#encrypt a file



# Import libraries

from cryptography.fernet import Fernet



# Declare Functions 

def writekey():

    #generate key and save it into a file

    k = Fernet.generate_key()
    with open("chave.key","wb") as key_file: 
        key_file.write(k)



def loadkey():

    # will load key from the current directory named chave.key

    return open("chave.key","rb").read()


# generate and write a new key
writekey()

#load the previously generated key and print value
k = loadkey()
print("key is " + str(k.decode('utf-8')))
print("hello/n")


#encode and convert to bytes to be suitable for encryption
mensagem = "challenge 06".encode()
print("Plaintext is " + str(mensagem.decode('utf-8')))


# initialize the Fernet class
f = Fernet(k)
# encrypt the message, f.encrypt() method encrypts the data passed
encrypted = f.encrypt(mensagem)

print("")
# print how it looks
print(encrypted)
