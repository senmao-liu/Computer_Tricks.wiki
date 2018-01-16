1. Crontab use UTC time, so use `date` command to check current UTC time and its difference with local time (just type `date` and then hit `enter`).
1. Use `;` to separate commands for a crontab job, e.g: `01 * * * * mkdir test1; mkdir test2;`
1. Crontab is parallel. The following two crontab jobs will generate dir `test5` first, then `test3`, then `test4`, then `test6`. So, there is no concern that one job's still running will block another coming job. However, they do share the global memory, we would better to make two giant memory consuming jobs away enough from each other.
```unix
11 01 * * * sleep 5m; mkdir /home/senmao/test3; mkdir /home/senmao/test4;
12 01 * * * mkdir /home/senmao/test5; sleep 5m; mkdir /home/senmao/test6;
```

