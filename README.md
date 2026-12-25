<img src=".github/banner.jpg" alt="Neru Scrapper, a price comparison tool for Shopee, Tokopedia and Lazada, as a barcode of the three names" width="100%">

# Neru Scrapper

Type a product once and put Shopee, Tokopedia and Lazada next to each other, in your terminal: price, rating, seller and category, plus a score per shop.

The score is out of 100. A lower average price earns up to 50, the average rating up to 30, and the number of products found up to 20.

**Before you compare:** only Shopee prices are real. Tokopedia and Lazada return randomly generated sample products for now, so don't base a purchase on them.

## A session

With Python 3.8 or newer: `pip install -r requirements.txt` (or `./install.sh`, or `install.bat` on Windows), then `python main.py`. It asks in Indonesian:

```
Masukkan kata kunci pencarian (atau 'quit' untuk keluar): laptop

Pilih platform:
1. Semua platform
2. Shopee saja
3. Tokopedia saja
4. Lazada saja
5. Platform khusus
Pilihan (1-5): 2
Jumlah hasil per platform (default 20):
```

After the results it offers the analysis and an export.

## In one line

```sh
python main.py -k "laptop" -p shopee -l 20 -e json -o laptop.json
```

- `-p` takes `shopee`, `tokopedia`, `lazada`, split by commas
- `-e` takes `json` or `txt`
- `SCRAPER_COUNTRY`, `SCRAPER_MAX_RESULTS` and `SCRAPER_TIMEOUT` override the defaults in `config.py`

## Good to know

- Shopee can block the request, and then the list is empty
- `csv` is accepted as an export format but does not work yet
- The files in `final_demo_output/` are sample data

MIT License.
