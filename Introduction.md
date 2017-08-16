# Introduction
## Detect and exploit file upload vulnerabilities

Let's say your are auditing a web application and you found a web page allowing file upload through a multipart encoded POST form. You want to test the underlying file upload server-side script to see if it is possible to take over the system. If you manage to upload and execute a web shell, you could completely control the operating system. Such file upload features are often used to let users choose an avatar or upload images in general, but can also be used to share documents or similar.

Considering that the target url is :

    http://192.168.1.42/myfiles/upload.php

This target url is supposed to have an upload form similar to the following :

![Typical file upload form](https://framapic.org/uHYar2KJWAW8/pjC4QglPDj5Z.png)
The file upload form is generally made of one file upload input and other several miscellaneous inputs for additional information. When sending a file to the underlying server, the system is supposed to check what type of file we are sending, its size and other things related to what the service is supposed to be. Traditionally, the file type is checked to match only the ones the server wants to accept (say images, jpg and png style). The file size is also often checked to limit users sending only small files.

The main problem is that checking the uploaded file type can be done using different techniques, and none is reliable. A clever combination of different checks must be used to reliably deny some file types to be upload (for more information, see the [OWASP unrestricted file upload page](https://www.owasp.org/index.php/Unrestricted_File_Upload)).