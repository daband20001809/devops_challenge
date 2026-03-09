# Troubleshooting High Disk Usage on NGINX Load Balancer VM

## Scenario

A production **Ubuntu 24.04 virtual machine** with **64GB storage** is
consistently reporting **99% disk usage**.

The VM is responsible for running **only one service: NGINX**, acting as
a **load balancer / reverse proxy** for upstream services.

Goal:

-   Identify root causes of disk usage
-   Evaluate impact to production traffic
-   Provide recovery steps
-   Provide long‑term prevention strategies

------------------------------------------------------------------------

# 1. Initial Investigation Steps

Before assuming the cause, first collect system information.

## Step 1 --- Verify disk usage

Check filesystem usage.

``` bash
df -h
```

Example output:

    Filesystem      Size  Used Avail Use% Mounted on
    /dev/sda1        64G   63G  500M  99% /

Confirms root partition is full.

------------------------------------------------------------------------

## Step 2 --- Identify which directory consumes space

``` bash
sudo du -h --max-depth=1 / | sort -hr
```

Focus on large directories such as:

    /var
    /home
    /opt
    /usr

Most NGINX related issues usually appear under:

    /var/log
    /var/cache

------------------------------------------------------------------------

## Step 3 --- Deep inspection

Drill into `/var`

``` bash
sudo du -h --max-depth=1 /var | sort -hr
```

Likely suspects:

    /var/log
    /var/lib
    /var/cache

------------------------------------------------------------------------

# 2. Possible Root Causes

Since the VM runs **only NGINX**, the most common causes are:

1.  Log file growth
2.  Log rotation failure
3.  Access log flood from high traffic
4.  Debug logging enabled
5.  NGINX cache filling disk
6.  Core dump files
7.  Zombie deleted files still open
8.  Security attack (DDoS / log spam)

Each scenario is described below.

------------------------------------------------------------------------

# 3. Root Cause Scenario 1 --- NGINX Access Logs Growing Unbounded

## Diagnosis

Check log directory:

``` bash
ls -lh /var/log/nginx
```

Example:

    access.log 45G
    error.log  2G

Confirm disk usage:

``` bash
du -sh /var/log/nginx/*
```

------------------------------------------------------------------------

## Why This Happens

Possible causes:

-   High traffic volume
-   Bots scraping the site
-   No log rotation configured
-   Logrotate failure

------------------------------------------------------------------------

## Impact

-   Disk becomes full
-   NGINX may fail to write logs
-   System services may fail to start
-   SSH login may fail if disk reaches 100%

------------------------------------------------------------------------

## Immediate Recovery

Truncate logs safely:

``` bash
sudo truncate -s 0 /var/log/nginx/access.log
```

or

``` bash
sudo > /var/log/nginx/access.log
```

Verify space:

``` bash
df -h
```

------------------------------------------------------------------------

## Long Term Fix

Enable log rotation:

Check config:

    /etc/logrotate.d/nginx

Example:

    /var/log/nginx/*.log {
        daily
        rotate 14
        compress
        missingok
        notifempty
        create 0640 www-data adm
        sharedscripts
        postrotate
            systemctl reload nginx
        endscript
    }

------------------------------------------------------------------------

# 4. Root Cause Scenario 2 --- Logrotate Not Running

## Diagnosis

Check logrotate status:

``` bash
systemctl status logrotate.timer
```

or

``` bash
logrotate -d /etc/logrotate.conf
```

------------------------------------------------------------------------

## Why This Happens

Possible causes:

-   logrotate cron disabled
-   timer service stopped
-   configuration error

------------------------------------------------------------------------

## Impact

Log files grow indefinitely.

Eventually:

    disk full
    system outage

------------------------------------------------------------------------

## Recovery

Force rotation:

``` bash
sudo logrotate -f /etc/logrotate.conf
```

Restart timer:

``` bash
sudo systemctl restart logrotate.timer
```

------------------------------------------------------------------------

# 5. Root Cause Scenario 3 --- Debug Logging Enabled

## Diagnosis

Check NGINX configuration:

``` bash
nginx -T | grep debug
```

Look for:

    error_log /var/log/nginx/error.log debug;

------------------------------------------------------------------------

## Why This Happens

Debug logging generates massive logs when traffic is high.

Often accidentally left enabled after troubleshooting.

------------------------------------------------------------------------

## Impact

Logs can grow **several GB per minute** under heavy traffic.

------------------------------------------------------------------------

## Recovery

Change to:

    error_log /var/log/nginx/error.log warn;

Reload NGINX:

``` bash
sudo systemctl reload nginx
```

------------------------------------------------------------------------

# 6. Root Cause Scenario 4 --- NGINX Cache Filling Disk

Some load balancers use NGINX caching.

## Diagnosis

Check cache directory:

``` bash
du -sh /var/cache/nginx
```

------------------------------------------------------------------------

## Why This Happens

If cache size is not limited:

    proxy_cache_path

NGINX stores unlimited cache objects.

------------------------------------------------------------------------

## Impact

Disk slowly fills over time.

------------------------------------------------------------------------

## Recovery

Clean cache:

``` bash
sudo rm -rf /var/cache/nginx/*
```

Add cache limit:

    proxy_cache_path /var/cache/nginx levels=1:2 keys_zone=mycache:10m max_size=2g inactive=60m;

------------------------------------------------------------------------

# 7. Root Cause Scenario 5 --- Deleted Files Still Held by Processes

Sometimes logs are deleted but disk space remains used.

## Diagnosis

Run:

``` bash
sudo lsof | grep deleted
```

Example:

    nginx 1234 www-data 3w REG 8,1 20G /var/log/nginx/access.log (deleted)

------------------------------------------------------------------------

## Why This Happens

A process still holds the file descriptor.

------------------------------------------------------------------------

## Impact

Disk appears full even though logs were removed.

------------------------------------------------------------------------

## Recovery

Restart NGINX:

``` bash
sudo systemctl restart nginx
```

------------------------------------------------------------------------

# 8. Root Cause Scenario 6 --- Core Dumps

If NGINX crashes repeatedly, core dump files may appear.

## Diagnosis

Search for large files:

``` bash
sudo find / -type f -size +1G
```

Example:

    /var/lib/systemd/coredump/core.nginx.3G

------------------------------------------------------------------------

## Impact

Core dumps quickly fill disk.

------------------------------------------------------------------------

## Recovery

Remove dumps:

``` bash
sudo rm -rf /var/lib/systemd/coredump/*
```

Limit core dumps:

    /etc/systemd/coredump.conf

------------------------------------------------------------------------

# 9. Root Cause Scenario 7 --- Security Attack (Log Flooding)

Attackers may intentionally generate large logs.

Example:

-   bot scraping
-   vulnerability scanning
-   DDoS attempts

------------------------------------------------------------------------

## Diagnosis

Check access log patterns:

``` bash
tail -n 100 /var/log/nginx/access.log
```

Look for repeated IPs:

    1.2.3.4 - - GET /wp-login.php
    1.2.3.4 - - GET /wp-admin

------------------------------------------------------------------------

## Impact

Logs grow extremely fast.

------------------------------------------------------------------------

## Recovery

Block IP:

    deny 1.2.3.4;

Or via firewall:

``` bash
sudo ufw deny from 1.2.3.4
```

Use WAF / rate limiting.

------------------------------------------------------------------------

# 10. Monitoring Improvements

To prevent recurrence:

### Disk Alerts

Set alerts at:

-   70%
-   85%
-   95%

------------------------------------------------------------------------

### Log Monitoring

Use:

-   Prometheus
-   Grafana
-   Loki

Track log growth rate.

------------------------------------------------------------------------

### Automated Cleanup

Example cron job:

``` bash
0 3 * * * truncate -s 0 /var/log/nginx/access.log
```

------------------------------------------------------------------------

# 11. Long Term Infrastructure Improvements

## Centralized Logging

Instead of storing logs locally:

-   ELK Stack
-   Loki
-   Cloud logging services

Logs are shipped off the VM.

------------------------------------------------------------------------

## Increase Disk Size

Example:

    64GB → 128GB

Provides additional buffer.

------------------------------------------------------------------------

## Containerized NGINX

Run NGINX in Kubernetes.

Logs streamed directly to:

-   Fluentd
-   Loki
-   Cloud logging

Reduces disk risk.

------------------------------------------------------------------------

# 12. Final Troubleshooting Workflow

Recommended production workflow:

1.  Verify disk usage (`df -h`)
2.  Identify large directories (`du`)
3.  Inspect `/var/log/nginx`
4.  Check logrotate status
5.  Inspect cache directories
6.  Check for deleted open files (`lsof`)
7.  Search for large files (`find`)
8.  Identify abnormal traffic patterns

------------------------------------------------------------------------

# Conclusion

For a VM running **only NGINX**, the most likely root causes are:

1.  Uncontrolled access logs
2.  Logrotate failure
3.  Debug logging enabled
4.  Cache directory growth
5.  Deleted files still held by processes
6.  Security attacks generating log floods

The solution involves:

-   Immediate disk cleanup
-   Service restart if required
-   Log rotation fixes
-   Monitoring improvements
-   Long-term logging architecture redesign
