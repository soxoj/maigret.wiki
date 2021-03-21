## Usage examples

Start a search for accounts with username `machine42` on top 500 sites from the Maigret DB.
```
maigret machine42
```

Start a search for accounts with username `machine42` on **all sites** from the Maigret DB.
```
maigret machine42 -a
```

Start a search [...] and generate HTML and PDF reports.
```
maigret machine42 -a -HP
```

Start a search for accounts with username `machine42` only on Facebook.
```
maigret machine42 --site Facebook
```

Extract information from the Instagram page by URL and start a search for accounts with found usernames.
```
maigret - --parse https://www.instagram.com/machine42
``` 
