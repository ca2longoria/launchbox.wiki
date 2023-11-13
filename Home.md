### What launchbox is for

### Version progress

#### v0.0_3.5_9.16

Working toward minor version 1
- [ ] boto3 source
  - [x] create ec2 instance
  - [ ] start ec2 instance
  - [ ] stop ec2 instance
  - [ ] terminate ec2 instance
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
- [ ] Action subclass per boto3 ec2 instance task
  - [x] create
  - [ ] start
  - [ ] stop
  - [ ] terminate
    - note, this one will need some double- or triple-checking