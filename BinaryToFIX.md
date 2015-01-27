#### BinaryToFIX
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

## Example

Imagine we have a pcap file containing lots of traffic. We know there is a FIX session on port 3031 that contains order flow. Lets pull it out, decode it and see whats happening:

```
BinaryToFIX -in capture.pcap -out messages.csv 
            -fields MsgType,SenderCompID,TargetCompID,SecurityID,ClOrdID,OrderID,ExecType,ClRejReason,Text
            -filter "tcp port 3031"
```