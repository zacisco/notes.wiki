## Install
https://nodejs.org/en/download/ - LTS

https://nodejs.org/en/download/current/ - Current

unpack to bin,include,man,share to /usr/local

or

unpack all to /opt

`chown -R root:root _path_to_nodejs_`

`chmod -R +w _path_to_nodejs_`

in /etc/profiles.d

`echo export PATH=$PATH:_path_to_nodejs_/bin > nodejs.sh`