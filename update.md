The `--update` argument allows you to pull the latest Root Crawler base images from Docker Hub. Keeping these images up to date ensures you’re using the most recent features, fixes, and performance improvements.
- `khub/root-crawler-base:latest`
- `khub/root-crawler-legacy:latest`

```bash
python3 ./root-crawler.py --update
```

![Screenshot](https://github.com/malwaredetective/root-crawler/blob/main/assets/root-crawler-update.png)

> Running `--update` before launching Root Crawler gives you a performance boost by updating your local Docker image cache. This reduces container start times and ensures you’re working with the latest environment.  

