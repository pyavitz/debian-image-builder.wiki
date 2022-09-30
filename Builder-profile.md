### profile.txt
Users can create a profile.txt file, which `make config` will read as your default choices.

* 1) create file
* 2) copy & paste
* 3) add user information

```sh
NAME=""
USERNAME=""
PASSWORD=""
VERSION=""
standard_packaging="1"
useracct="0"
LOCALE=""
TIMEZONE="" 
USER_NAMESERVER1=""
USER_NAMESERVER2=""
```
* Example (profile.txt)
```sh
NAME="Marvin"
USERNAME="marvin"
PASSWORD="board"
VERSION="$LATEST_STABLE"   # Options: $LATEST_LTS / $LATEST_STABLE
standard_packaging="1"
useracct="0"
LOCALE="en_US.UTF-8"
TIMEZONE="America/New_York"
USER_NAMESERVER1="8.8.8.8"
USER_NAMESERVER2="8.8.4.4"
```