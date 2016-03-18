**Problem**:
> The rate that CSV files are gathered from the gmail account machines@dosomething.org exceeds the rate the files are being processed. The CSV files are "backing up", the time to process the users and send communications is taking too long.

**Solution**:
> Ensure the rate that `mbc-user-import.php` is running matches the typical rate that files are arriving to the email account. The consumer application in the `user import` process can be triggered to run as soon as the producer application is complete via a Jenkins job or run independently as a timed job. In the case of a timed job, the time interval must be less than the producer application time period to prevent file processing backup.

> An example of a known problem was when a CSV file was being sent for each user. CSV files should contain all of the intended user import data for a period of time (typically 5 minutes). Files per user resulted in hundreds of files waiting to be processed which at the time was only happening every 5 minutes.
