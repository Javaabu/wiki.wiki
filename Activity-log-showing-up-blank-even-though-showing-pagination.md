This is a weird error where you see the pagination links in the activity logs but no records.
The issue has been observed on a server running PHP 7.3 and MySQL8.0 with 200K+ activity log records. (Observed on Dobiqueen, 2G RAM, 04/12/2020)
After upgrading to PHP 7.4, the issue produced the actual error instead of giving an empty set. The actual error was the MySQL was running out of sort memory.

To resolve the issues, activity log was configured to daily clean up the logs and remove all records older than 30 days.