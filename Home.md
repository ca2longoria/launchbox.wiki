### What launchbox is for

Launching EC2 instances with extreme prejudice (toward convenience).

### Version progress

#### v0.0_5.5_16.16

Working toward minor version 1
- [x] boto3 source
  - [x] create ec2 instance
  - [x] start ec2 instance
  - [x] stop ec2 instance
  - [x] terminate ec2 instance
- [x] Action class matters
  - [x] Action schema
  - [x] table of classes, added to dynamically
- [x] Config class matters
  - [x] Config schema
  - [x] find config files method
- [x] passing configs to actions
  - [x] config args to file paths
  - [x] conversion of file path to Config object
  - [x] passing config objects into specified Action
- [x] Action subclass per boto3 ec2 instance task
  - [x] create
  - [x] start
  - [x] stop
  - [x] terminate
    - note, this one will need some double- or triple-checking
    - double-checking using name passed in as `<Launch-instance>.terminate(name)`

#### v0.1_0.2_0.5

Working toward minor version 2
- [ ] get network connecting to newly started instance
  - [ ] ENC or something, Elastic Network Connection I think?
  - [ ] auto-create one on new instance if specified in profile config file
- [ ] buildup steps on start
  - [ ] class or function for profile config to startup user script
  - [ ] packages specified in config file
  - [ ] packages actually install

#### Future versions
- major version 1
  - [ ] proper logging
    - [ ] inclusion of logging module
    - [ ] regular application within the config and action classes
  - [ ] call Lambda function from phone or www-facing API
    - [ ] all actions callable this way