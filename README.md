## Terraform | AWS SSM SessionManager | Packer

### This REPO includes three scenarios tested AWS SSM Session Manager
- AWS SSM-SessionManager Demo with VPC Endpoint
- AWS SSM-SessionManager Without VPC Endpoint
- AWS SSM-SessionManager S3 Gateway Endpoint with customerized AMI


### Install SessionManager Plugin on your laptop
```
https://docs.aws.amazon.com/systems-manager/latest/userguide/install-plugin-macos-overview.html
```
```
curl "https://s3.amazonaws.com/session-manager-downloads/plugin/latest/mac_arm64/session-manager-plugin.pkg" -o "session-manager-plugin.pkg"
```
```
sudo installer -pkg session-manager-plugin.pkg -target /

sudo ln -s /usr/local/sessionmanagerplugin/bin/session-manager-plugin /usr/local/bin/session-manager-plugin
```
```
rm -rf session-manager-plugin.pkg 
```

### Install Packer on your laptop
```
https://developer.hashicorp.com/packer/integrations/hashicorp/amazon
```

### Run below command to Install packer plugin
```packer plugins install github.com/hashicorp/amazon```
```
Installed plugin github.com/hashicorp/amazon v1.8.4 in "/home/mk-ubuntu/.config/packer/plugins/github.com/hashicorp/amazon/packer-plugin-amazon_v1.8.4_x5.0_linux_amd64"
```

### Run below command to verify
```packer plugins installed```

### Expected Output
```
/home/mk-ubuntu/.config/packer/plugins/github.com/hashicorp/amazon/packer-plugin-amazon_v1.8.4_x5.0_linux_amd64