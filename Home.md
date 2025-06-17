## Root Crawler 🐧

This Wiki contains additional information on the commands that are built into root-crawler.py.

```bash
python3 ./root-crawler.py --help
```

| Command | Description |
| --- | --- |
| `--random` | Play a random level. |
| `--difficulty [STRING]` | Specify a difficulty for `--random`. |
| `--flag [STRING]` | Submit a flag. |
| `--hint` | Display a hint for the current level. |
| `--level [INT]` | Play a specific level. |
| `--port [INT]` | Customize the local SSH port for the challenge containers. [Default 2222] |
| `--progress` | Display all levels, difficulties and your current progress. |
| `--reset` | Reset all progress in the local database. |
| `--status` | Show details about the current active level and running container. |
| `--stop` | Stop all active containers related to root-crawler. |
| `--purge` | Stop and remove all containers related to root-crawler. |
| `--update` | Pull the latest root-crawler base images from Docker Hub. |