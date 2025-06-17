The `--flag` argument will allow you to submit a flag after successfully rooting a box. 
- Flags are typically found at `/root/root.txt` on the target system.
- Each flag is a randomly generated MD5 hash.
- Submitting a valid flag tracks your accomplishment within the local SQLite database: `/database/root_crawler.db`.

The flags can *usually* be found at `/root/root.txt`. All flags are comprised of a random MD5 sum.

```bash
python3 ./root-crawler.py --flag [MD5_SUM]
```

![Screenshot](https://github.com/malwaredetective/root-crawler/blob/main/assets/root-crawler-flag.png)

