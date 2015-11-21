## OpenSSH

* List keys  

  ```
  $ ssh-keygen -D /usr/local/lib/scd-pkcs11.so`
  ssh-rsa AAAAB3Nza...
  ```
* Place the key in your `authorized_keys` file on the target host, e.g.  

  ```
  $ echo "ssh-rsa AAA..." >>~/.ssh/authorized_keys
  ```
* Log in  

  ```
  $ ssh -oIdentitiesOnly=no -I /usr/local/lib/scd-pkcs11.so user@smartcardvm
  ```  
  ... or prepare your `.ssh/config` accordingly:  

  ```
   Host smartcardvm
  	PKCS11Provider /usr/local/lib/scd-pkcs11.so
  	IdentitiesOnly no
  	User user
  ```
