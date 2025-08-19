* **Difficulty**: Hard
* **Categories**: Cron Jobs, GTFOBins
* **Description**: A misconfigured cron job can be exploited via wild card expansion.
* **Author**: malwaredetective

After logging into the box, we identify a `credentials.txt` file within our home directory. The file contains instructions on how to access a web application that appears to be running locally. 

```
hacker@root-crawler-level-16:~$ cat credentials.txt
URL: http://127.0.0.1:5000/demo
Username: hacker
Password: iwantACC3$$totheDEMO!

Make sure you don't lose these credentials!
```

> This walkthrough is still a work in progress. 