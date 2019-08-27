# TLS Knowledge Base: AES GCM Ciphers

Sometimes small things can be complex obstacles.

AES GCM Ciphers are AEAD Ciphers, they can sign the plaintext without third-party tools.

We have a small example program by OpenSSL: https://github.com/openssl/openssl/blob/master/demos/evp/aesgcm.c

But we need to modify a few steps to use it for TLS decryption. Lets see what wireshark debug file provides us:

```
key expansion[104]:
| 05 86 4c 73 ca e5 16 8c e5 6e d6 b8 f0 d1 74 61 |..Ls.....n....ta|
| 4b c4 59 6a 77 84 09 71 a2 4c bc 97 d0 e8 b3 23 |K.Yjw..q.L.....#|
| d1 c9 c3 3f c5 da aa b3 c4 30 cc c3 95 f6 ec 9f |...?.....0......|
| c7 fa 92 70 2f fe 64 81 b6 d0 85 d5 ac b9 62 54 |...p/.d.......bT|
| 3d 4a 34 a5 cc f2 fb c7 66 5c c2 ad 6b 73 39 6f |=J4.....f\..ks9o|
| dd 73 a5 34 fb 47 fc 0b 08 0f 6c 25 d0 43 ce f1 |.s.4.G....l%.C..|
| 27 71 7f c1 8b 01 cf 95                         |'q......        |
Client Write key[16]:
| 05 86 4c 73 ca e5 16 8c e5 6e d6 b8 f0 d1 74 61 |..Ls.....n....ta|
Server Write key[16]:
| 4b c4 59 6a 77 84 09 71 a2 4c bc 97 d0 e8 b3 23 |K.Yjw..q.L.....#|
Client Write IV[4]:
| d1 c9 c3 3f                                     |...?            |
Server Write IV[4]:
| c5 da aa b3                                     |....            |

[...]
[ ---- Cutted some not so important info ----- ]
[...]

dissect_ssl enter frame #24 (first time)
packet_from_server: is from server - FALSE
  conversation = 0x55c4a5d422b0, ssl_session = 0x55c4a5d42d30
  record: offset = 0, reported_length_remaining = 53
dissect_ssl3_record: content_type 23 Application Data
decrypt_ssl3_record: app_data len 48, ssl state 0x43F
packet_from_server: is from server - FALSE
decrypt_ssl3_record: using client decoder
ssl_decrypt_record ciphertext len 48
Ciphertext[48]:
| 9d 30 2f 94 47 e2 1b 9d 67 06 d0 e2 de ef 6f 84 |.0/.G...g.....o.|
| fc 3c a6 36 10 97 3b 8c eb 17 a2 a6 4e 98 09 71 |.<.6..;.....N..q|
| 2d 6e 4d 16 1a b3 8d 7b 57 05 0a 41 c3 35 f5 9c |-nM....{W..A.5..|
nonce[12]:
| d1 c9 c3 3f 9d 30 2f 94 47 e2 1b 9d             |...?.0/.G...    |
AAD[13]:
| 00 00 00 00 00 00 00 01 17 03 03 00 18          |.............   |
auth_tag(OK)[16]:
| 2d 6e 4d 16 1a b3 8d 7b 57 05 0a 41 c3 35 f5 9c |-nM....{W..A.5..|
Plaintext[24]:
| 54 45 53 54 49 4e 47 20 54 48 45 20 47 43 4d 20 |TESTING THE GCM |
| 43 49 50 48 45 52 53 0a                         |CIPHERS.        |
ssl_add_record_info stored decrypted record seq=0 nxtseq=24 flow=0x55c4a5d43f30
dissect_ssl_payload decrypted len 24
decrypted app data fragment[24]:
| 54 45 53 54 49 4e 47 20 54 48 45 20 47 43 4d 20 |TESTING THE GCM |
| 43 49 50 48 45 52 53 0a                         |CIPHERS.        |
process_ssl_payload: no heuristics dissector, falling back to handle 0x7fae7827a190 (http-over-tls)
process_ssl_payload: found handle 0x7fae7827a190 (http-over-tls)
packet_from_server: is from server - FALSE
```

To decrypt the packet, we modify the openssl example program:

```
/*
 * Copyright 2012-2016 The OpenSSL Project Authors. All Rights Reserved.
 *
 * Licensed under the Apache License 2.0 (the "License").  You may not use
 * this file except in compliance with the License.  You can obtain a copy
 * in the file LICENSE in the source distribution or at
 * https://www.openssl.org/source/license.html
 */

/*
 * Simple AES GCM test program, uses the same NIST data used for the FIPS
 * self test but uses the application level EVP APIs.
 */
#include <stdio.h>
#include <openssl/bio.h>
#include <openssl/evp.h>

/* AES-GCM test data from NIST public test vectors */
// Not anymore test data from NIST public test vectors, we overwrote it with my test data

static const unsigned char gcm_key[] = {
        0x05 ,0x86 ,0x4c ,0x73 ,0xca ,0xe5 ,0x16 ,0x8c ,0xe5 ,0x6e ,0xd6 ,0xb8 ,0xf0 ,0xd1 ,0x74 ,0x61
};
static const unsigned char gcm_iv[] = {
        0xd1 ,0xc9 ,0xc3 ,0x3f ,0x9d ,0x30 ,0x2f ,0x94 ,0x47 ,0xe2 ,0x1b ,0x9d
};
static const unsigned char gcm_aad[] = {
        0x00 ,0x00 ,0x00 ,0x00 ,0x00 ,0x00 ,0x00 ,0x01 ,0x17 ,0x03 ,0x03 ,0x00 ,0x18
};
/*
static const unsigned char gcm_ct[] = {
        **0x9d ,0x30 ,0x2f ,0x94 ,0x47 ,0xe2 ,0x1b ,0x9d** ,0x67 ,0x06 ,0xd0 ,0xe2 ,0xde ,0xef ,0x6f ,0x84,
        0xfc ,0x3c ,0xa6 ,0x36 ,0x10 ,0x97 ,0x3b ,0x8c ,0xeb ,0x17 ,0xa2 ,0xa6 ,0x4e ,0x98 ,0x09 ,0x71,
        _0x2d ,0x6e ,0x4d ,0x16 ,0x1a ,0xb3 ,0x8d ,0x7b ,0x57 ,0x05 ,0x0a ,0x41 ,0xc3 ,0x35 ,0xf5 ,0x9c_
};
*/
static const unsigned char gcm_ct[] = {
        0x67 ,0x06 ,0xd0 ,0xe2 ,0xde ,0xef ,0x6f ,0x84,
        0xfc ,0x3c ,0xa6 ,0x36 ,0x10 ,0x97 ,0x3b ,0x8c ,0xeb ,0x17 ,0xa2 ,0xa6 ,0x4e ,0x98 ,0x09 ,0x71,
};
static const unsigned char gcm_tag[] = {
        0x2d ,0x6e ,0x4d ,0x16 ,0x1a ,0xb3 ,0x8d ,0x7b ,0x57 ,0x05 ,0x0a ,0x41 ,0xc3 ,0x35 ,0xf5 ,0x9c
};


void aes_gcm_decrypt(void)
{
    EVP_CIPHER_CTX *ctx;
    int outlen, tmplen, rv;
    unsigned char outbuf[1024];
    printf("AES GCM Decrypt:\n");
    printf("Ciphertext:\n");
    BIO_dump_fp(stdout, gcm_ct, sizeof(gcm_ct));
    ctx = EVP_CIPHER_CTX_new();
    /* Select cipher */
    EVP_DecryptInit_ex(ctx, EVP_aes_128_gcm(), NULL, NULL, NULL);
    /* Set IV length, omit for 96 bits */
    EVP_CIPHER_CTX_ctrl(ctx, EVP_CTRL_GCM_SET_IVLEN, sizeof(gcm_iv), NULL);
    /* Specify key and IV */
    EVP_DecryptInit_ex(ctx, NULL, NULL, gcm_key, gcm_iv);
    /* Zero or more calls to specify any AAD */
    EVP_DecryptUpdate(ctx, NULL, &outlen, gcm_aad, sizeof(gcm_aad));
    /* Decrypt plaintext */
    EVP_DecryptUpdate(ctx, outbuf, &outlen, gcm_ct, sizeof(gcm_ct));
    /* Output decrypted block */
    printf("Plaintext:\n");
    BIO_dump_fp(stdout, outbuf, outlen);
    /* Set expected tag value. */
    EVP_CIPHER_CTX_ctrl(ctx, EVP_CTRL_GCM_SET_TAG, sizeof(gcm_tag),
                        (void *)gcm_tag);
    /* Finalise: note get no output for GCM */
    rv = EVP_DecryptFinal_ex(ctx, outbuf, &outlen);
    /*
     * Print out return value. If this is not successful authentication
     * failed and plaintext is not trustworthy.
     */
    printf("Tag Verify %s\n", rv > 0 ? "Successful!" : "Failed!");
    EVP_CIPHER_CTX_free(ctx);
}

int main(int argc, char **argv)
{
    aes_gcm_decrypt();
}
```

This is a short script  we compile with: `gcc -o out test2.c -L /usr/lib -lcrypto -lssl`
(1.0.2r from OpenSSL, API changes eventually in 1.1.0)

Then we get:

```
AES GCM Decrypt:
Ciphertext:
0000 - 67 06 d0 e2 de ef 6f 84-fc 3c a6 36 10 97 3b 8c   g.....o..<.6..;.
0010 - eb 17 a2 a6 4e 98 09 71-                          ....N..q
Plaintext:
0000 - 54 45 53 54 49 4e 47 20-54 48 45 20 47 43 4d 20   TESTING THE GCM 
0010 - 43 49 50 48 45 52 53 0a-                          CIPHERS.
Tag Verify Successful!
```

What do we learn from this (It looks so easy when it works)?

The ciphertext in GCM mode is significantly a different ciphertext than in CBC mode. And instead of telling that in RFCs with a large warning, we see:

The first 4 byte are the real IV, one for client and one for server.
Then, we have 8 byte random but unencrypted "IV-part", here **0x9d ,0x30 ,0x2f ,0x94 ,0x47 ,0xe2 ,0x1b ,0x9d** (marked with \*\* in our C script, too). These are the first 8 byte. Together, this combination of bytes is called "nonce". What a nonce is knows everyone who is reading this, it is a sequence but for cryptography (real explanation can be found on wikipedia).

The last 16 bytes in our ciphertext is the gcm_tag, auth_tag or auth called byte sequence: (marked with \_)
_0x2d ,0x6e ,0x4d ,0x16 ,0x1a ,0xb3 ,0x8d ,0x7b ,0x57 ,0x05 ,0x0a ,0x41 ,0xc3 ,0x35 ,0xf5 ,0x9c_. The remaining bytes in the ciphertext are the real ciphertext bytes we want to decrypt.

important note: The TLS sequence we need for the encryption, too, is incremented for every TLS Record. Client and server have independent counter (altough they shouldn't differ much in real world since TLS Records are not send by one and ignored by the other side.) 