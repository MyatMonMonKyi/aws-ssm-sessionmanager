## Check Packer Plugin
``` 
packer plugin installed
```

### Check AWS credentials & account
```
cat ~/.aws/credentials
cat ~/.aws/config
aws iam list-users
```

### Build Packer Image
```
packer build -var-file="variables.pkrvars.hcl" .
```
### Cleanup AMI

```
# 1. Query built AMI
aws ec2 describe-images --owners self --query 'Images[*].[ImageId,Name,BlockDeviceMappings[*].Ebs.SnapshotId]' --output table

# 2. Delete AMI & Snapshot
aws ec2 deregister-image --image-id ami-xxxxxxxx && \
aws ec2 delete-snapshot --snapshot-id snap-yyyyyyyy 
```
