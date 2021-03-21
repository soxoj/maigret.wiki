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

Start a search for accounts with username `machine42` only on US and Japanese sites.
```
maigret michael --tags en,jp
```

Start a search for accounts with username `machine42` only on sites related to software development.
```
maigret michael --tags coding
```

Start a search for accounts with username `machine42` on uCoz sites only (mostly CIS countries).
```
maigret michael --tags ucoz
```
