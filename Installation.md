# Install dependencies

You will need openssl/libressl, libassuan, libgpg-error and libgcrypt.

Debian/Ubuntu:

```
apt install libgpg-error-dev libgcrypt11-dev libassuan-dev libssl-dev
```

macOS/OSX/Homebrew:

```
brew install libressl libassuan libgcrypt libgpg-error
```

# Compile and install the module

```
./configure
make
make install
```

# Setup gpg-agent socket

SCD-PKCS#11 tries to find the gpg-agent socket in the following order:

1. If set, use `$GPG_AGENT_INFO`
1. If set, use `$GNUPGHOME` and add `/S.gpg-agent`
1. Use `~/.gnupg/S.gpg-agent`

Starting from GnuPG version 2.1 the GPG_AGENT_INFO is no longer used with GnuPG. If your gpg-agent socket is not in any of the places listed above, please set GPG_AGENT_INFO manually, e.g. in /etc/X11/Xsession.d/90gpg-agent:

```
agent_sock=$(gpgconf --list-dirs | grep ^agent-socket: | cut -d: -f2)
export GPG_AGENT_INFO=${agent_sock}:0:1
```

Check your path using

```
gpgconf --list-dirs |grep agent-socket
```
