### Dynamobackup util
* [Source](https://github.com/bchew/dynamodump)
* has a single dep `boto`
* writes backup to local dump dir - `dump/$source_table`
* will not read aws config from ENV
* dump dir removed if backup fails

``` sh
# Backup alpha.cmd.io_config table
$ python dynamodump.py \
	-m backup \
	-s alpha.cmd.io_config \
	--accessKey $AWS_ACCESS_KEY_ID \
	--secretKey $AWS_SECRET_ACCESS_KEY  \
	--region $AWS_DEFAULT_REGION

# Restore table - backup expected to be in dir 'dump/alpha.cmd.io_config'.
# NOTE: all data in destination will be deleted
# Source table and destination table are required
$ python dynamodump.py \
	-m restore \
	-s alpha.cmd.io_config \
	-d restored-alpha.cmd.io_config \
	--accessKey $AWS_ACCESS_KEY_ID \
	--secretKey $AWS_SECRET_ACCESS_KEY  \
	--region $AWS_DEFAULT_REGION
```

Things to note, possibly change:
* doesn’t support consistent reads
* uses default dynamodb page size
