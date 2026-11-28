# MalAPI.io Scraper

A Selenium scraper that collects Windows API abuse data from [MalAPI.io](https://malapi.io/) into a CSV.

MalAPI.io, built by the security researcher mr.d0x, catalogues malware by how it behaves, mapping malicious code to the Windows APIs it calls instead of starting from reverse engineering.

## What it collects

For each API entry on the site:

- malware name
- DLL that exposes the API
- syntax (the function signature)

## Files

| File | Description |
| --- | --- |
| `MalApi.py` | The scraper |
| `MalApi.ipynb` | Notebook version with the parsing steps |
| `MalApi.csv` | Output: 429 records |

## Run it

```bash
pip install selenium pandas
python MalApi.py
```

Chrome and a matching ChromeDriver are required.

## Stack

Python, Selenium, pandas
