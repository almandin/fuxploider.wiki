# Introduction
## Detect and exploit file upload vulnerabilities

Let's say your are auditing a web application and you found a web page allowing file upload through a multipart encoded POST form. You want to test the underlying file upload server-side script to see if it is possible to take over the system. If you manage to upload and execute a web shell, you could completely control the operating system. Such file upload features are often used to let users choose an avatar or upload images in general, but can also be used to share documents or similar.

Considering that the target url is :

    http://192.168.1.42/myfiles/upload.php

This target url is supposed to have an upload form similar to the following :
