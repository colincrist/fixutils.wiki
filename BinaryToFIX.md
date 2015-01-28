## BinaryToFIX
This command line application can read FIX messages from log files or packet captures (.pcap) and writes CSV containing a row per message with just the fields you want in each row. If the message does not have that field in then a blank is written. 
```
usage: org.messageforge.fixutil.bin2fix.BinaryToFIX
-appDict <arg>       Application dictionary
-appOnly             Filter session messages
-compIDs <arg>       Filter Sender/TargetCompIDs (comma separated)
-dir <arg>           Directory (all files will be parsed
-fields <arg>        Fields (comma separated). Use "Bytes" to display the
                      raw message
-filter <arg>        Packet filter
-in <arg>            Input file
-millis              Convert latency to milliseconds
-msgTypes <arg>      Filter message types (comma separated)
-out <arg>           Output file
-pcap                Indicates this is a pcap file and needs reassembly
-sessionDict <arg>   Session dictionary (or both if pre FIX5.0)
```

### Packet Capture Example

Say we have a pcap file containing lots of traffic. We've recorded the capture with tcpdump or maybe a download from something like a Corvil appliance. We know there is a FIX session on port 3031 that contains order flow. Lets pull it out, decode it and see whats happening - you will need to have [[libpcap|http://www.tcpdump.org/]] installed for this to work.


```
BinaryToFIX -in capture.pcap -out messages.csv 
            -fields MsgType,SenderCompID,TargetCompID,SecurityID,ClOrdID,OrderID,ExecType,ClRejReason,Text
            -filter "tcp port 3031"
```

The results in the following CSV:

```
"Capture Timestamp","Capture Micros","Latency","MsgType","SenderCompID","TargetCompID","SecurityID","ClOrdID","OrderID","ExecType","CxlRejReason","Text"
"20150127-10:29:00.626","1422354540626175","","D","BANKA","BROKER","EUR 2Y","37c9df75-b0c","","","",""
"20150127-10:29:00.637","1422354540637598","11423","8","BROKER","BANKA","EUR 2Y","37c9df75-b0c","20150127422.0","0","",""
"20150127-10:29:00.662","1422354540662951","","D","BANKA","BROKER","EUR 3Y","76c781cb-cfb","","","",""
"20150127-10:29:00.665","1422354540665779","2828","8","BROKER","BANKA","EUR 3Y","76c781cb-cfb","20150127423.0","0","",""
"20150127-10:29:00.710","1422354540710473","","D","BANKA","BROKER","EUR 4Y","1b8e2f94-132","","","",""
"20150127-10:29:00.713","1422354540713233","2760","8","BROKER","BANKA","EUR 4Y","1b8e2f94-132","20150127424.0","0","",""
"20150127-10:29:00.741","1422354540741122","","D","BANKA","BROKER","EUR 5Y","20b335f2-36c","","","",""
"20150127-10:29:00.742","1422354540742088","","D","BANKA","BROKER","EUR 2Y","9b7cba00-cca","","","",""
"20150127-10:29:00.743","1422354540743266","2144","8","BROKER","BANKA","EUR 5Y","20b335f2-36c","20150127425.0","0","",""
```

For any message that has at least one of the fields set that we define we get a row containing the fields and values if they're set - if the field is not present we just get a blank. 

As the input is a pcap file, there is a capture timestamp in microseconds. This allows BinaryToFIX to give a latency between any `NewOrderSingle` or `OrderCancelReplaceRequest` and its corresponding `ExecutionReport` (correlated by `ClOrdID`) - you get the latency on the row with the `ExecutionReport`

The filter is a libpcap filter expression and its important that the filter matches a unique FIX TCP/IP stream as BinaryToFIX uses a simple way to deal with fragmented packets at the moment.

For the latency figures to be meaningful, one must ensure the capture was timely especially when dealing with a high throughput. A `tcpdump` on the local machine to the FIX engine may be better than nothing but it will affect the load on that machine and NIC. Better to offload the capture to a network sniffer or a dedicated machine with NIC designed for packet capture.

### Log File Example

Most FIX engines log messages to a file in their raw format and sometimes that file contains other logging between the messages. BinaryToFIX can search and extract FIX messages from logs files before using QuickFIX to parse and extract the fields you're interested in. Any non-FIX data in the logs is quietly ignored.

```
BinaryToFIX -in logfile.log -out messages.csv 
            -fields MsgType,SenderCompID,TargetCompID,SecurityID,ClOrdID,OrderID,ExecType,ClRejReason,Text
```

The only difference in the output CSV is that as we don't have any capture timestamps, no latency calculations can be made so those columns are missing from the output.

### Building and Using

You'll need a pcap library on the machine you run BinaryToFIX on - http://www.winpcap.org or http://www.tcpdump.org. The project has a simple ant `build.xml` file that builds the project in the `target` directory.

The code includes Eclipse `.project` and `.classpath` files.