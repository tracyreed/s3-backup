# s3-backup

A historical Python 2 utility written by Tracy Reed on March 15, 2007. It queries the Bacula backup catalog for full backup volumes, uploads them to Amazon S3, and removes the local copies after upload. It uses a file lock to prevent multiple instances from running simultaneously.

The original source has been recovered from the author's website and preserved here without modernization or refactoring.

- Author: Tracy Reed
- Original date: March 15, 2007
- Original blog post: [s3-backup.py](https://tracyreed.org/blog/s3-backuppy/)
- Source: [s3-backup.py](s3-backup.py)

## Historical context

This code predates the modern AWS SDK and uses Python 2, MySQLdb, and the early `bitbucket` S3 library. It is preserved as an example of software written in 2007, not as a maintained or supported backup solution.

**Do not run this script against a live backup environment.** It uses obsolete dependencies, assumes a particular Bacula database and filesystem layout, and deletes local backup volumes. The credentials and bucket name in the original source are placeholders.

The source is presented in its historically recovered form; it has not been updated for modern Python or AWS APIs.
