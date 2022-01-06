The OOCSI mission is to create a simple systems-interaction fabric for use by designers. 

## What is OOCSI?

OOCSI is a message-based communication framework that connects clients across different platforms or programming languages. OOCSI allows to send, receive and broadcast messages with arbitrary content.

There are two basic types of components in an OOCSI network: several clients and one server. The OOCSI **server** can either be running on your own computer (that's called "local") or it runs on a server in the cloud. There is more information about the [OOCSI server](https://github.com/iddi/oocsi/wiki/OOCSI-server). 

OOCSI **clients** are the active components of an OOCSI system; they send and receive data, subscribe to channels, and synchronize their data with each other. Clients can come in many forms and sizes. Some of them are connecting to OOCSI from embedded platforms like Arduinos and ESPs, some others are connecting from a website, a desktop application, or a Python script. Therefore, we have prepared several different [[client libraries|OOCSI clients]] that you can include in your code and connect to OOCSI to send and receive data in a very simple way. You can find a simple example on the [Getting Started](https://github.com/iddi/oocsi/wiki/Getting-started) page.

## How to use OOCSI

**Step 1** is to find an OOCSI server. If you are using OOCSI in education such as in class or project at the university, ask your teacher about the server. If you are planning to use OOCSI in research, your department might be running a server already. Alternatively, you can run your own [[OOCSI server|OOCSI server]]. It's actually quite easy and great for local testing and troubleshooting.

**Step 2** is to get started with your [[OOCIS client|OOCSI-clients]]. Depending on the platform that you use for prototyping and making, you need to choose one of our client libraries. If you cannot find a fitting library, let us know, perhaps we can whip something up quickly.

And that's it for [getting started](https://github.com/iddi/oocsi/wiki/Getting-started).


## How OOCSI works internally

The entire OOCSI ecosystem is open-source and available from GitHub. If you interested in understanding the OOCSI communication protocol or if you would like to implement an OOCSI client for a new platform, find some more information here: [[OOCSI protocol|oocsi-protocol]]