# OOCSI server versions

The OOCSI server is available in *two different versions*, with or without WebSocket support. The version with WebSocket support is a much larger download (~50MB) and available from a separate GitHub repository: [OOCSI Server with WebSocket](https://github.com/iddi/oocsi-web/releases). The version without WebSocket support is smaller (~250k) and still supports all other client platforms, such as Java, Processing, Android, Python, C/C++, OSC and Pd or Max/MSP. For this version, please follow instructions below:

## Download ##

The server comes as a pre-compiled .jar file: [OOCSI_server.jar](https://github.com/iddi/oocsi/releases/download/server_version_1.7/OOCSI_server.jar) (~250kB)

## Running / Configuration ##

It can be run simply by double-clicking on the JAR file in most operating systems. There are, however, command line parameters that are explained in the following:   

Switch on logging to a file with:

	java -jar OOCSI_server.jar -logging

Allow for a certain maximum number of clients to be connected (here, 55):

	java -jar OOCSI_server.jar -clients 55

Run the server on a specific port (instead of 4444 which is the default):

	java -jar OOCSI_server.jar -port 4545

Of course, all parameters can be used at the same time, like this:

	java -jar OOCSI_server.jar -logging -clients 55 -port 4545 