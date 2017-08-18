    usage: fuxploider.py [-h] [-d postData] [--proxy proxyUrl]
                         [--proxy-creds [credentials]] [-f integer]
                         [--cookies omnomnom] [--uploads-path path]
                         [-t templateName] [-r regex] -u target
                         [--not-regex regex] [--true-regex regex]
                         [-l listOfExtensions | -n n] [-v | -vv | -vvv] [-s] [-y]

    optional arguments:
      -h, --help            show this help message and exit
      -d postData, --data postData
                            Additionnal data to be transmitted via POST method. Example : -d "key1=value1&key2=value2"

      --proxy proxyUrl      Proxy information. Example : --proxy "user:password@proxy.host:8080"

      --proxy-creds [credentials]
                            Prompt for proxy credentials at runtime. Format : 'user:pass'

      -f integer, --filesize integer
                            File size to use for files to be created and uploaded (in kB).

      --cookies omnomnom    Cookies to use with HTTP requests.
                            Example : PHPSESSID=aef45aef45afeaef45aef45&JSESSID=AQSEJHQSQSG

      --uploads-path path   Path on the remote server where uploads are put. Example : '/tmp/uploads/'

      -t templateName, --template templateName
                            Malicious payload to use for code execution detection. Default is to use every known templates.
                            For a complete list of templates, see the TEMPLATE section.

      -r regex, --regex-override regex
                            Specify a regular expression to detect code execution. Overrides the default code execution
                            detection regex defined in the template in use.

      -l listOfExtensions, --legit-extensions listOfExtensions
                            Legit extensions expected, for a normal use of the form, comma separated.
                            Example : 'jpg,png,bmp'

      -n n                  Number of common extensions to use. Example : -n 100
      -v                    Verbose mode
      -vv                   Very verbose mode
      -vvv                  Much verbose, very log, wow.
      -s, --skip-recon      Skip recon phase, where fuxploider tries to determine what extensions are expected and
                            filtered by the server. Needs -l switch.
                            
      -y                    Force detection of every entry points without asking to continue each time one is found.

    Required named arguments:
      -u target, --url target
                            Web page URL containing the file upload form to be tested.
                            Example : http://test.com/index.html?action=upload
      --not-regex regex     Regex matching an upload failure
      --true-regex regex    Regex matching an upload success

    [TEMPLATES]
    Templates are malicious payloads meant to be uploaded on the scanned remote server. Code execution detection is
      done based on the expected output of the payload.
    	Default templates are the following (name - description) : 
    	  * 'phpinfo' - Basic php file (plain text) with simple call to phpinfo().
    	  * 'nastygif' - Valid GIF file with basic call to phpinfo() in the comments section of the file

# Output verbosity
Options : `-v -vv -vvv`

These options can be used to set the verbosity levels. There are four verbosity levels, the default level is 0, where info, warning error and critical messages are displayed along with python traceback if any.
- **0** : Shows info messages, displaying information on successful exploitation of vulnerabilities.
- **1** : Shows debug messages, displaying information on what fuxploider attempted to exploit vulnerabilities, event if it failed
- **2** : Displays HTTP response headers for each HTTP request sent by fuxploider
- **3** : Also displays HTTP response text/content from the tested server, along with headers

# Target manipulation
Options : `-u --not-regex --true-regex -s -l -r --uploads-path --cookies -f -d`

Mandatory options for target specification are `--url`, `--not-regex` and `--true-regex`. At least one detection regex must be specified, either the true or the not regex, both can be used together.
## Target specification
Option : `-u, --url`
The provided url is expected to be one displaying a file upload form, not the final destination of the form itself.

Example : `fuxploider --url http://127.0.0.1/dvfu/vulnerabilities/fu4.php --not-regex "Sorry"`

The provided url contains a file upload form, displayed for the users to send files. The *action* field of the form can be anything, fuxploider will detect it and use it without having to specify it.
## Successful uploads detection
Option : `--true-regex, --not-regex`

The true regex is meant to match a file upload success, while the not regex is expected to match a file upload failure. It can be any valid regex as of defined by the standard *re* package of python3.

The main thing to consider when choosing between using a true regex or a not regex is the eventual code execution detection we want. If only the not regex is specified, without any other switch, code execution detection is not possible. On the other hand, code execution detection is possible through the use of the true regex.

The main goal is to have a regex matching the url to request in order to trigger code execution. For example, if the server responds displaying a link, even a partial/relative one, we can use the true regex to match it and be able to automatically request it. The response is then parsed to detect code execution depending on the template in use (more information in the templates section).

`fuxploider --url http://127.0.0.1/dvfu/vulnerabilities/fu4.php --true-regex to be continued ...`
