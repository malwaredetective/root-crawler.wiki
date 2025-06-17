The `--level` argument will launch a specific level of Root Crawler.
- Each instance always starts you with low-privilege credentials: `hacker:hacker`
- SSH connection information, including the IP address and port, will be clearly printed to your screen.

```bash
python3 ./root-crawler.py --level 0
```

![Screenshot](https://github.com/malwaredetective/root-crawler/blob/main/assets/root-crawler-level.png)

> The extra SSH options in the command below help you connect more easily to temporary or dynamically created challenge instances:
> - `-o UserKnownHostsFile=/dev/null` prevents saving the server’s SSH fingerprint to your local `known_hosts` file.
> - `-o StrictHostKeyChecking=no avoids` warning prompts when connecting to new or changing hosts.
>
> This is especially useful for Root Crawler, where instances are frequently spun up and destroyed—saving you from annoying interruptions and manual confirmations each time you connect.
> 
> ```bash
> ssh -o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no hacker@127.0.0.1 -p 2222
> ```

