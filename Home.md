The OOCSI mission is to create a simple systems-interaction fabric for use by designers. 

## What it is

OOCSI is a message-based communication framework that connects clients across different platforms or programming languages. OOCSI allows to send, receive and broadcast messages with arbitrary content.

There are two basic components that form an OOCSI network: the client and the server. While the server can be started from the command line (see here), the client interface need to be embedded in other code and allows this code to access the OOCSI network, to send and receive data in a simple way. You can find a simple example under [Getting Started](https://github.com/iddi/oocsi/wiki/Getting-started).

## How to use OOCSI

Find a [[server|running-an-oocsi-server]], use a [[client|OOCSI-clients]]. That simple.
Ok, this is the fundament, but how to use it in real-life? We have collected a few use case scenarios to show how to use OOCSI. You can check the different scenarios and see which one fits best, then tweak it to your needs:

* [[System design, group design project using different prototypes together|use-case:-system-design]]
* [[Probes, data collection from distributed probes in a network|use-case:-probes]]
* [[Micro-Services, number-crunching, machine learning in the network|use-case:-micro-services]]
* [[Dashboard, visualising data from multiple sources|use-case:-dashboard]]

If you discover an interesting scenario that is not listed above, please contact us.


## How OOCSI works internally

The entire OOCSI ecosystem is open-source and available from GitHub. If you interested in understanding the OOCSI communication protocol or if you would like to implement an OOCSI client for a new platform, find some more information here: [[OOCSI protocol|oocsi-protocol]]