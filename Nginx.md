# Docker + SSL
`docker run -d --restart always --name api-gateway -p 80:80 -p 443:443 -v /path/to/file/nginx.conf:/etc/nginx/conf.d/default.conf -v /path/to/file/.htpasswd:/.htpasswd -v /etc/letsencrypt/live/domain/fullchain.pem:/etc/ssl/certs/fullchain.pem -v /etc/letsencrypt/live/domain/privkey.pem:/etc/ssl/private/privkey.pem nginx`
***
# Regex
## Nginx location
Nginx location block section have a search order, a modifier, an implicit match type and an implicit switch to whether stop the search on match or not. the following array describe it for regex.
```
# -------------------------------------------------------------------------------------------------------------------------------------------
# Search-Order      Modifier       Description                                                        Match-Type        Stops-search-on-match
# -------------------------------------------------------------------------------------------------------------------------------------------
#     1st              =           The URI must match the specified pattern exactly                  Simple-string              Yes
#     2nd              ^~          The URI must begin with the specified pattern                     Simple-string              Yes
#     3rd            (None)        The URI must begin with the specified pattern                     Simple-string               No
#     4th              ~           The URI must be a case-sensitive match to the specified Rx      Perl-Compatible-Rx      Yes (first match)
#     4th              ~*          The URI must be a case-insensitive match to the specified Rx    Perl-Compatible-Rx      Yes (first match)
#     N/A              @           Defines a named location block.                                   Simple-string              Yes
# -------------------------------------------------------------------------------------------------------------------------------------------
```
## Capturing group
Capturing group, expression evaluation `()` are supported, this example `location ~ ^/(?:index|update)$` match url ending with _example.com/index_ and _example.com/update_
```
# ------------------------------------------------------------------------------------------
#    ()    : Group/Capturing-group, capturing mean match and retain/output/use what matched
#            the pattern inside (). the default bracket mode is "capturing group" while (?:)
#            is a non capturing group. example (?:a|b) match a or b in a non capturing mode
# ------------------------------------------------------------------------------------------
#    ?:    : Non capturing group
#    ?=    : Positive look ahead
#    ?!    : is for negative look ahead (do not match the following...)
#    ?<=   : is for positive look behind
#    ?<!   : is for negative look behind
# ------------------------------------------------------------------------------------------
```
## The forward slash
Not to confuse with the regex slash `\`, In nginx the forward slash `/` is used to match any sub location including none example `location /`. In the context of regex support the following explanation apply
```
# -----------------------------------------------------------------------------------------
#     /    : It doesn't actually do anything. In Javascript, Perl and some other languages,
#            it is used as a delimiter character explicitly for regular expressions.
#            Some languages like PHP use it as a delimiter inside a string,
#            with additional options passed at the end, just like Javascript and Perl.
#            Nginx does not use delimiter, / can be escaped with \/ for code portability
#            purpose BUT this is not required for nginx / are handled literally
#            (don't have other meaning than /)
# -----------------------------------------------------------------------------------------
```
## Other regex chars
Here is a non exhaustive list of regex expression that can be used
```
# -----------------------------------------------------------------------------------------
#     ~     : Enable regex mode for location (in regex ~ mean case-sensitive match)
#     ~*    : case-insensitive match
#     |     : Or
#     ()    : Match group or evaluate the content of ()
#     $     : the expression must be at the end of the evaluated text 
#             (no char/text after the match) $ is usually used at the end of a regex 
#             location expression. 
#     ?     : Check for zero or one occurrence of the previous char ex jpe?g
#     ^~    : The match must be at the beginning of the text, note that nginx will not perform 
#             any further regular expression match even if an other match is available 
#             (check the table above); ^ indicate that the match must be at the start of 
#             the uri text, while ~ indicates a regular expression match mode.
#             example (location ^~ /realestate/.*)
#             Nginx evaluation exactly this as don't check regexp locations if this 
#             location is longest prefix match.
#     =     : Exact match, no sub folders (location = /)
#     ^     : Match the beginning of the text (opposite of $). By itself, ^ is a 
#             shortcut for all paths (since they all have a beginning).
#     .*    : Match zero, one or more occurrence of any char
#     \     : Escape the next char
#     .     : Any char 
#     *     : Match zero, one or more occurrence of the previous char
#     !     : Not (negative look ahead)
#     {}    : Match a specific number of occurrence ex. [0-9]{3} match 342 but not 32
#             {2,4} match length of 2, 3 and 4
#     +     : Match one or more occurrence of the previous char 
#     []    : Match any char inside
# --------------------------------------------------------------------------------------------
```
# Reverse Proxy
```nginx
  location / {
    proxy_set_header Upgrade           $http_upgrade;
    proxy_set_header Connection        "upgrade";
    proxy_set_header Host              $host;
    proxy_set_header X-Real-IP         $remote_addr;
    proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-Host  $host;
    proxy_set_header X-Forwarded-Port  $server_port;

    proxy_pass http://127.0.0.1:3000;
    proxy_http_version  1.1;
    proxy_cache_bypass  $http_upgrade;
  }
```
[source](https://linuxize.com/post/nginx-reverse-proxy/)
***
# Restricting Access with HTTP Basic Authentication
1. Password file creation utility such as `apache2-utils` (Debian, Ubuntu) or `httpd-tools` (RHEL/CentOS/Oracle Linux).
2. `htpasswd -B -b -c /path/to/file user password` - create file with _user_ and _password_
    * `htpasswd -B -b /path/to/file user password` - add _user_ and _password_ to file
3. Add next to your's nginx.conf:
```nginx
auth_basic           "Administrator’s Area"; # any message text for secured page
auth_basic_user_file /path/to/file;
```
[Source](https://docs.nginx.com/nginx/admin-guide/security-controls/configuring-http-basic-authentication/)