## OpenSSH

* Preparation: Store or generate a public/private key pair on the smart card's authentication slot (id 03). A certificate is not needed for OpenSSH.

* List keys  

  ```
  $ ssh-keygen -D /usr/local/lib/scd-pkcs11.so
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

## OpenVPN Client

* Preparation: Store or generate a public/private key pair on the smart card's authentication slot (id 03). In addition a signed certificate should be stored as certificate object in slot id 03 as well.

* Server: Configure a normal TLS based OpenVPN server according to your requirements. ([example](https://openvpn.net/index.php/open-source/documentation/howto.html#server))

* Client: Configure a normal TLS based OpenVPN client ([example] (https://openvpn.net/index.php/open-source/documentation/howto.html#client)), but replace `cert` and `key` options with pkcs11 related entries:

  ```
  pkcs11-providers /usr/local/lib/scd-pkcs11.so
  pkcs11-id 'SektionEins\x20GmbH/OpenPGP\x2DCard/D27600012401020/Virtual\x20token/03'
  pkcs11-cert-private 0
  pkcs11-private-mode 1
  ```

  `pkcs11-id` was queried:
  ```
  openvpn --show-pkcs11-ids /usr/local/lib/scd-pkcs11.so
  ```
  ... or on OSX:
  ```
  /Applications/Tunnelblick.app/Contents/Resources/openvpn/default --show-pkcs11-ids /usr/local/lib/scd-pkcs11.so
  ```

  `pkcs11-private-mode 1` means to use the C_Sign method.

  `pkcs11-cert-private 0` means access to certificate objects will be done without login. Actually GnuPG handles tokens logins for us, so C_Login is not even implemented in scd-pkcs11.

