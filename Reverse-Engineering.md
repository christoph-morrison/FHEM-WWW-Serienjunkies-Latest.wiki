Get data from serienjunkies.org:
```
## Data Retrieval

curl 'https://serienjunkies.org/api/releases/latest' \
  -H 'authority: serienjunkies.org' \
  -H 'pragma: no-cache' \
  -H 'cache-control: no-cache' \
  -H 'accept: application/json, text/plain, */*' \
  -H 'user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_4) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/81.0.4044.138 Safari/537.36' \
  -H 'dnt: 1' \
  -H 'sec-fetch-site: same-origin' \
  -H 'sec-fetch-mode: cors' \
  -H 'sec-fetch-dest: empty' \
  -H 'referer: https://serienjunkies.org/' \
  -H 'accept-language: de-DE,de;q=0.9,en-US;q=0.8,en;q=0.7,fr;q=0.6,lb;q=0.5,da;q=0.4' \
  -H 'cookie: __cfduid=d3f412fcfba9019f1f536822211d34d8b1562938270' \
  --compressed
```

Will get: [latest.json](https://github.com/christoph-morrison/mod-Serienjunkies/blob/master/reverse_engineering/latest.json)