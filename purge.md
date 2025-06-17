The `--purge` argument is used to completely terminate and remove all containers associated with Root Crawler. Unlike `--stop`, which only halts the containers, `--purge` will remove them entirely from your system.
- Stops any running Root Crawler containers.
- Permanently deletes all Root Crawler containers from your environment.
- Frees up disk space and resets your container environment.

```bash
python3 ./root-crawler.py --purge
```

![Screenshot](https://github.com/malwaredetective/root-crawler/blob/main/assets/root-crawler-purge.png)