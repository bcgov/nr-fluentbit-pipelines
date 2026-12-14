# Deploy Fluent Bit to NRM On-Prem Servers

This repository contains all the files needed to deploy Fluent Bit to NRM on-prem servers. There are two deployment methods available:

1. Push-button automated pipeline
2. Command line deployment
## Deploy using push-button automated pipeline

To deploy Fluent Bit using the automated pipeline, refer to [this](https://apps.nrs.gov.bc.ca/int/confluence/x/1Q3cBg) page.

The deployment records the selected Fluent Bit release in Broker: the server's `fluentBitRelease` override, or the base release if no override is set. This is the release requested for installation, not an independent runtime version check.

## Deploy using command line

To deploy Fluent Bit using the command line, refer to [this](https://apps.nrs.gov.bc.ca/int/confluence/x/3AYtBw) page.
