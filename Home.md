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

#### v0.1_4.4_6.6

Working toward minor version 2
- [x] get network connecting to newly started instance
  - [x] ~ENC or something, Elastic Network Connection I think?~
    - this wasn't it; it was a Subnet auto-assign public ipv4 setting
  - [x] auto-create one on new instance if specified in profile config file
    - new Subnet with autoassign works for public internet connection
- [x] buildup steps, packages
  - [x] packages specified in config file
  - [x] packages actually install
- [x] buildup steps, git
  - [x] git clone working
    - [x] https
    - [x] ssh
      - need this to pull private github repositories
- [x] BUGS
  - [x] terminate() fails when it selects certain instances
    - terminated and shutting-down instances now ignored

#### v0.2_2.3_3.5

Working toward minor version 3
- [ ] buildup steps, archives
  - [ ] wget/curl archive and extract
  - [x] S3 archive and extract, or pull whole stored dir
- [x] dynamic script schema via metaclass
  - [x] metaclass and table
  - [x] checking through each script for matching key
- [x] BUGS
  - [x] git conf object underscore-keys
    - so order doesn't matter, because right now it does

#### Future versions

- major version 1
  - [ ] proper logging
    - [ ] inclusion of logging module
    - [ ] regular application within the config and action classes
  - [ ] call Lambda function from phone or www-facing API
    - [ ] all actions callable this way