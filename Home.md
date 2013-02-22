To prep a batch run,

1. global database table of plotid, rx, input file urls, ipaddress, fvsvariant, task id, status, output file urls
2. push input files to S3 

Performing a batch run, the workflow goes roughly like this:

1. `vagrant test up` OR `ec2up` [fire up the instances]
1. `fab test start batch1` OR `fab prod start batch1`   [ Local machine divies up the plots among instances ]
1. ... each server fires off celery tasks for each of their plots...
1. ... workers start cranking away (fvs, parsing, etc) ...
1. ... tasks write output files to S3 and publishes output status to global table.
1. Service runs to query global table and publish status report as html

```
servers: 19
tasks queued: 440000
tasks running: 
tasks failed:
tasks completed:
```