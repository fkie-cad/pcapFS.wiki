Information about SSL/TLS decryption support and documentation.

# Testing EXPORT cipher suites

The support of creating pcaps for testing is gone in newer openssl versions. If you want export cipher suites for testing then building openssl on your own is a possible way.

This is a possible archive for testing the connections and therefore generating pcap files we analyze with pcapFS:

https://www.openssl.org/source/old/1.0.2/openssl-1.0.2.tar.gz

unpack it and then change into the folder:

```
/config enable-heartbeats enable-ssl2 enable-ssl3 enable-ssl3-method enable-weak-ssl-ciphers enable-rc5 enable-camellia enable-seed enable-shared
make depend
make -j9
make build_apps #This is needed to get a openssl binary in the apps folder.
```

You may install the software to some place fitting to your needs, but for testing it is also possible just to keep the source folder. Then you can test the software this way:

`LD_LIBRARY_PATH=$(pwd) ldd apps/openssl`

You should be able to see now the compiled libraries for libssl and libcrypto while the other binaries are loaded from the operating system. All EXPORT cipher suites should be available now:

```
openssl-1.0.2 $ LD_LIBRARY_PATH=$(pwd)  ./apps/openssl ciphers -v | grep EXP
EXP-EDH-RSA-DES-CBC-SHA SSLv3 Kx=DH(512)  Au=RSA  Enc=DES(40)   Mac=SHA1 export
EXP-EDH-DSS-DES-CBC-SHA SSLv3 Kx=DH(512)  Au=DSS  Enc=DES(40)   Mac=SHA1 export
EXP-DH-RSA-DES-CBC-SHA  SSLv3 Kx=DH/RSA   Au=DH   Enc=DES(40)   Mac=SHA1 export
EXP-DH-DSS-DES-CBC-SHA  SSLv3 Kx=DH/DSS   Au=DH   Enc=DES(40)   Mac=SHA1 export
EXP-DES-CBC-SHA         SSLv3 Kx=RSA(512) Au=RSA  Enc=DES(40)   Mac=SHA1 export
EXP-RC2-CBC-MD5         SSLv3 Kx=RSA(512) Au=RSA  Enc=RC2(40)   Mac=MD5  export
EXP-RC4-MD5             SSLv3 Kx=RSA(512) Au=RSA  Enc=RC4(40)   Mac=MD5  export
```

Using `openssl s_client` and `openssl s_server` it should be possible to generate traffic and dump it using a network sniffing utility like tcpdump. Since the openssl binaries are linked dynamically it should be possible to read out the client's SSL secrets using a LD_PRELOAD in the `openssl s_client` command:

