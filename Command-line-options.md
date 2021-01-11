### Usernames

`maigret username1 username2 ...`

You can specify several usernames separated by space. Username(s) option is **mandatory**. If you just want to start a service mode (e.g. self-check, see below), you can specify `-` as a username to skip search. 

### Run flags

`--parse` - Parse page by URL and extract username and IDs to use for search.

### Verbose settings

`--info` - Display service information. (loglevel=INFO)

`-v`, `--verbose` - Display extra information and metrics. _(loglevel=WARNING)_

`-d`, `--debug` - Display debugging information and sites responses. _(loglevel=DEBUG)_

### Service flags

`--version` - Display version information and dependencies.

`--self-check` - Do self-checking for sites and database and disable non-working ones **for current search session** by default. Useful for testing new internet connection (it depends on provider/hosting on which sites there will be censorship stub or captcha display). After checking Maigret asks if you want to save updates, answering y/Y will rewrite the local sites database.
