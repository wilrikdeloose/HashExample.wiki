Welcome the documentation of this Java example for encrypting and hashing passwords.

# Software design

Below you will find the class diagram of this example. As you can see it is a console application. A 3-tier architecture however is implemented so that you can use the logic in the BLL-package to easily integrate it in your own application.

You can request a specific encryptor implementation from the EncrypterFactory class through the static method getEncrypter(EncryptionAlgorithm) which returns the specified PasswordEncrypter.

![Class diagram](https://github.com/wilrikdeloose/HashExample/blob/master/uml/Class%20diagram.png?raw=true)
[(see full screen)](https://github.com/wilrikdeloose/HashExample/blob/master/uml/Class%20diagram.png?raw=true)