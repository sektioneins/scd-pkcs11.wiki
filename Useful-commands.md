* GPG card status (works with GPG v2 only!)

  ```
  gpg2 --card-status
  ```

* List all objects (keys, certificates)

  ```
  pkcs11-tool --module /usr/local/lib/scd-pkcs11.so -O
  ```
