* **Difficulty**: Easy
* **Categories**: SSH, Password Cracking
* **Description**: The users home directory contains a password-protected SSH key for the root user. The password used to secure the SSH key can be easily cracked, allowing you to escalate your privileges to root.
* **Author**: malwaredetective

After logging into the box, you discover some files within your home directory. 

```
hacker@root-crawler-level-11:~$ ls -l
total 8
-rw-r--r-- 1 hacker hacker  208 Aug 17 17:42 note.txt
-r-------- 1 hacker hacker 1876 Aug 17 17:42 root.key
```

The `note.txt` file contains a message about using the `root.key` to access a database server. 

```
hacker@root-crawler-level-11:~$ cat note.txt
Hey,

You can use the private key 'root.key' to log into the database server as root and troubleshoot the error we've been getting.
The passphrase is the one we always use. Let me know if you find anything!
```

Analyzing the SSH key, it does appear to be password protected. If this SSH key is using a weak password, than we may be able to crack it. 

```
hacker@root-crawler-level-11:~$ cat root.key
-----BEGIN OPENSSH PRIVATE KEY-----
b3BlbnNzaC1rZXktdjEAAAAACmFlczI1Ni1jdHIAAAAGYmNyeXB0AAAAGAAAABBGGvMps6
rI+EQWqmEgbX8FAAAAGAAAAAEAAAEXAAAAB3NzaC1yc2EAAAADAQABAAABAQCs8J2JRcl6
uNNagFMZe+VcdA+9qgqSuNsZ3gCDysTCILrxBfFC1YTQRB31hnzHOCVK/Q1Dm1qhyRyeE6
bNkZwhiycJcFRIZv8YczK5u56+uUs93Ybd45Of0J1MOw4A+DBiFG3OGXyG8x0Hhp6iF5Ut
jsIqHyxlZZsCn5U6+sHg+S15VsTLw2ZAnowc/q1UjGn1M/4DvXX+hrFuAdKwkC/+NmBiZk
IyLdRZfUkQRv/nSCn0cSrofeFWg3ImIoFCj2vRXGr7utr1U7nwLUleiN+OmuIsjdGTcSZg
r75A44vWy8GQu+F9UguT93wIqS1GVnGKFQ+pwbFGZY/JBvxUa8cbAAAD0CPwQWxAO7DsuX
CqffiYK3k2wNDn/9WN5Y9LRNY4OJpFeau1fNQUmzypGy2+S0t5Lx731nkplCp+X+tWZSl6
Jhqo8w5Nsalwueln71IbrQTZsafh4zGBWfCJ6KDo87kkTpB4AblAuaSh9onf8KrJnClfWx
PhPrRT6FcYQh6kznCXxpZd1gYpUD+At108T7My3E6gqCjG4Xdn34aIUvIzj4UypGL6QwMA
d+Q55S2XNVLIs7HgLXgwfA6ovfovv82xohqCSGFCffsfvQegw2dY1pCdShCoyPJ8Z+Qg1z
xzm0kJLpvLHVvvLNrYBd5/Emlh8GNdUduZZ6GrgbPNJBYL8bPxrvExqxab2vFL1pEVNnZK
dfezrKFSCZSPGuNwfxDqVy9KkKU0/ht+5uaAdgNdyb8f4lOY9D6dQ0MFRTCcT9X7VO9XmK
zvQbyVJZoyCuzam6rSZsXTdNoA9dccxcz4+EXCPAldwJ6ji8EkboUXfkMLGWXXfta3W5+3
s3XjkdQzGEMAdvzk0b8DQY4339DlcWlOvAHnl+Eb+tZ6WoHP54PNNtTskv0T79Smkt6str
fFvt126rHbxrIhuDtRtQK0WS65OSxEkIO3advvVSzT1IwBXarXisNvAQCmbVrxzHFwLpxH
QbQDbcE0KA6zc7Xw31BNWkgUE54Kw4fvRqz1ziICbDIZK7Mcev3lsP+TtPz5qWIeN8SzTg
rd6TJ3bM9Jkr2RrJ22iJADuRl7kwaqz2o9KP5uvMNF0r3s9pApW3WO7tefB9V8QIZ+UcgM
/I+Vvd98jhPAS1rfR3uutBjctTBAz9cpw4xF/rVT2xq6nksq/bzgKP7D/jCOiitiF6xoRt
iVmKjD0Iqd3GgAmIGBm2t97v6DOBbxGQmgaq8aCk6d7KPCII/du420OJ3OKQ7sK/TISadz
edzakNXFk/K5j+uNPwXAZx0OXfi8WWvQ/kze6Q5f0pd5y2gMdrluntoXyo+nXYdauXrFBP
Rc5SllSKF0eY7D4slrvwC3WCEScOCRg38dAYJc9tTQeH7nRbzNz/Fjvx+Cjw8/izOigZa6
lC6i2ecMs4hwnS1SXq78r1uqHpHYGzeyD3MNRKJ6cJKMtSFXi5g6rrVU+0kS5T07HVH7by
she2d9gxCmRMHjbFf8g5YuRKs911gkR2EUzhV35Tsg4fqUhfElELFKDEABCpwIYfahiHsJ
+3nmeJ0Kt3xFRx0z+mRt3AVYONGx2tH9rvwg4k/OW3wnB8mXQkOrAqk5pFpXX7YKGdPii8
6H4TPJlDEeepSjOmWDftvlF2DA4ko=
-----END OPENSSH PRIVATE KEY-----
```

To start, copy the SSH key to another machine with password cracking software. I copied it to a Virtual Machine using Kali Linux with JohnTheRipper installed. `john` comes with some additional utilities that can help us when cracking passwords.

First, use `ssh2john` to convert the SSH key into a crackable hash format that can be interpreted by `john`. 

```
──(kali㉿kali)-[~/Documents/root-crawler]
└─$ ssh2john root.key > root.hash      
```

```                                                                                                                                                                                                                                           
┌──(kali㉿kali)-[~/Documents/root-crawler]
└─$ cat root.hash  
root.key:$sshng$6$16$461af329b3aac8f84416aa61206d7f05$1334$6f70656e7373682d6b65792d7631000000000a6165733235362d637472000000066263727970740000001800000010461af329b3aac8f84416aa61206d7f05000000180000000100000117000000077373682d727361000000030100010000010100acf09d8945c97ab8d35a8053197be55c740fbdaa0a92b8db19de0083cac4c220baf105f142d584d0441df5867cc738254afd0d439b5aa1c91c9e13a6cd919c218b270970544866ff187332b9bb9ebeb94b3ddd86dde3939fd09d4c3b0e00f83062146dce197c86f31d07869ea217952d8ec22a1f2c65659b029f953afac1e0f92d7956c4cbc366409e8c1cfead548c69f533fe03bd75fe86b16e01d2b0902ffe3660626642322dd4597d491046ffe74829f4712ae87de1568372262281428f6bd15c6afbbadaf553b9f02d495e88df8e9ae22c8dd193712660afbe40e38bd6cbc190bbe17d520b93f77c08a92d4656718a150fa9c1b146658fc906fc546bc71b000003d023f0416c403bb0ecb970aa7df8982b7936c0d0e7ffd58de58f4b44d638389a4579abb57cd4149b3ca91b2dbe4b4b792f1ef7d67929942a7e5feb5665297a261aa8f30e4db1a970b9e967ef521bad04d9b1a7e1e3318159f089e8a0e8f3b9244e907801b940b9a4a1f689dff0aac99c295f5b13e13eb453e85718421ea4ce7097c6965dd60629503f80b75d3c4fb332dc4ea0a828c6e17767df868852f2338f8532a462fa43030077e439e52d973552c8b3b1e02d78307c0ea8bdfa2fbfcdb1a21a824861427dfb1fbd07a0c36758d6909d4a10a8c8f27c67e420d73c739b49092e9bcb1d5bef2cdad805de7f126961f0635d51db9967a1ab81b3cd24160bf1b3f1aef131ab169bdaf14bd6911536764a75f7b3aca15209948f1ae3707f10ea572f4a90a534fe1b7ee6e68076035dc9bf1fe25398f43e9d43430545309c4fd5fb54ef5798acef41bc95259a320aecda9baad266c5d374da00f5d71cc5ccf8f845c23c095dc09ea38bc1246e85177e430b1965d77ed6b75b9fb7b375e391d43318430076fce4d1bf03418e37dfd0e571694ebc01e797e11bfad67a5a81cfe783cd36d4ec92fd13efd4a692deacb6b7c5bedd76eab1dbc6b221b83b51b502b4592eb9392c449083b769dbef552cd3d48c015daad78ac36f0100a66d5af1cc71702e9c4741b4036dc134280eb373b5f0df504d5a4814139e0ac387ef46acf5ce22026c32192bb31c7afde5b0ff93b4fcf9a9621e37c4b34e0adde932776ccf4992bd91ac9db6889003b9197b9306aacf6a3d28fe6ebcc345d2bdecf690295b758eeed79f07d57c40867e51c80cfc8f95bddf7c8e13c04b5adf477baeb418dcb53040cfd729c38c45feb553db1aba9e4b2afdbce028fec3fe308e8a2b6217ac6846d89598a8c3d08a9ddc68009881819b6b7deefe833816f11909a06aaf1a0a4e9deca3c2208fddbb8db4389dce290eec2bf4c849a77379dcda90d5c593f2b98feb8d3f05c0671d0e5df8bc596bd0fe4cdee90e5fd29779cb680c76b96e9eda17ca8fa75d875ab97ac504f45ce5296548a174798ec3e2c96bbf00b758211270e091837f1d01825cf6d4d0787ee745bccdcff163bf1f828f0f3f8b33a28196ba942ea2d9e70cb388709d2d525eaefcaf5baa1e91d81b37b20f730d44a27a70928cb521578b983aaeb554fb4912e53d3b1d51fb6f2b217b677d8310a644c1e36c57fc83962e44ab3dd75824476114ce1577e53b20e1fa9485f12510b14a0c40010a9c0861f6a1887b09fb79e6789d0ab77c45471d33fa646ddc055838d1b1dad1fdaefc20e24fce5b7c2707c9974243ab02a939a45a575fb60a19d3e28bce87e133c994311e7a94a33a65837edbe51760c0e24a$24$358
```

Then use `john -w=/usr/share/wordlists/rockyou.txt root.hash` to attempt to crack the password. Eventually, you should be able to crack the SSH key and identify the password: `jessica`. 

> When I originally created this challenge, I used the password `ugotpwned` when creating `root.key`. However, that password took *painfully* long to crack, so I recently updated the password to something further up on the rockyou.txt wordlist: https://github.com/malwaredetective/root-crawler/commit/b331862eea32018c1327cc570866b2d9a054d083. The intent of the challenge is to confirm that you know how to crack a password protected SSH key, not waste your time waiting for a password to crack. 

```
──(kali㉿kali)-[~]
└─$ john -w=/usr/share/wordlists/rockyou.txt root.hash 
Using default input encoding: UTF-8
Loaded 1 password hash (SSH, SSH private key [RSA/DSA/EC/OPENSSH 32/64])
Cost 1 (KDF/cipher [0=MD5/AES 1=MD5/3DES 2=Bcrypt/AES]) is 2 for all loaded hashes
Cost 2 (iteration count) is 24 for all loaded hashes
Will run 8 OpenMP threads
Press 'q' or Ctrl-C to abort, almost any other key for status
jessica          (root.key)     
1g 0:00:00:01 DONE (2025-08-17 14:26) 0.6896g/s 44.13p/s 44.13c/s 44.13C/s 123456..charlie
Use the "--show" option to display all of the cracked passwords reliably
Session completed. 
```

Now with your new found credentials, you can use `root.key` to SSH into the localhost as the root user and fully compromise the target. 

```
hacker@root-crawler-level-11:~$ ssh -i root.key root@localhost
Enter passphrase for key 'root.key':
Welcome to Ubuntu 24.04.2 LTS (GNU/Linux 6.6.87.2-microsoft-standard-WSL2 x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

This system has been minimized by removing packages and content that are
not required on a system that users do not log into.

To restore this content, you can run the 'unminimize' command.

The programs included with the Ubuntu system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Ubuntu comes with ABSOLUTELY NO WARRANTY, to the extent permitted by
applicable law.
```

```
root@root-crawler-level-11:~# id
uid=0(root) gid=0(root) groups=0(root)
```


