Back to [[Home]] or go to [Development Wiki](https://github.com/xtrmstep/FhdSettings/wiki)
***
The Settings service provides initial data for setting up crawler and analytical services at first start.
It can be requested to obtain the following:

1. Crawler settings
  1. Default crawler rules
  2. Crawler rules per domain
  3. Initial seed for the URL Frontier
2. Analyzer settings
  1. Rules to extract different numeric measures

The service is read-write so the client can save data to share it between other worker-services.