Welcome to the e2sar-java wiki!

## Overview
E2SAR-JAVA is a JNI wrapper for [E2SAR](https://github.com/JeffersonLab/E2SAR). This library seeks to reproduce the functionality of E2SAR while avoiding copying of data as much as possible. For functionality of E2SAR, please refer to the [wiki](https://github.com/JeffersonLab/E2SAR/wiki). This wiki will outline the differences in the Java implementation

The packages in E2SAR-JAVA are as follows:
* `org.jlab.hpdf` - These contain the major classes used by client facing code. These classes have a `private long nativeXX` field which stores the pointer to the native instance created.
* `org.jlab.hpdf.cli` - These contain command line executables. So far only [lbadm](https://github.com/JeffersonLab/E2SAR/blob/main/bin/lbadm.cpp) has been reproduced from native code 
* `org.jlab.hpdf.config` - This package contains config class for Segmenter and Reassembler and are 1:1 mappings to SegmenterFlags and ReassemblerFlags in E2sar
* `org.jlab.hpdf.messages` - These classes are instantiated on the native side to pass data back to the Java code on function calls.
* `org.jlab.hpdf.exceptions` - Contains `E2sarNativeException` which is thrown whenever an exception occurs in native functions.

## `org.jlab.hpdf` classes

All of these classes (except for `E2sarUtil` which uses static calls) contain a `private long nativexxPointer` which stores a pointer to the corresponding native E2SAR class. This is how you maintain state across different function calls in JNI. 
**As a result of this design choice you need to call `free()` on these objects before they go out of scope otherwise there will be memory leaks**

### `EJFATUri.java`

Wrapper class for `e2sar::EjfatUri`, which allows to parse and generate EJFAT-compliant URI formats. There are 2 constructors 
```java
public EjfatURI(String uri, Token token, boolean preferv6)throws E2sarNativeException;
public EjfatURI(String uri) throws E2sarNativeException; // this uses default Admin token privelge, and preferV6 = false
```
Where:
- `uri` is a string formatted according to the rules [here](https://github.com/JeffersonLab/E2SAR/wiki/Integration#ejfat_uri-formats)
- `token` is an indicator of the token type provided in the URI string (`EjfatUri.Token.[admin,intance,session]`)
- `preferV6` is a flag telling the object how to convert the hostname in the URI into an address. The URI supports providing control plane address as either IPv4 address, IPv6 address or a hostname. In the case of a hostname (i.e. `ejfats://token@somehostname:12345/`), it may resolve to both IPv4 or IPv6 address and this flag indicates the preference to use the IPv6 address. It has no effect if the control plane host is specified by IP address (i.e. `ejfats://token@192.168.100.1:12345/`)

### `LbManager.java`

Wrapper class for `e2sar::LBManager`, which implements the gRPC communications functionality with the LB. The constructors for LbManager are:
```java
public LbManager(EjfatURI uri, boolean validateServer, boolean useHostAddress)throws E2sarNativeException;
public LbManager(EjfatURI uri, boolean validateServer, boolean useHostAddress, String[] sslCredOpts, boolean sslCredOptsFromFile) throws E2sarNativeException;
```
Where:
- `uri` is the EjfatUri object. **The `uri` is copied internally (not by reference), so you would have to free the EjfatUri instance created yourself (see [Lbadm.java](https://github.com/JeffersonLab/e2sar-java/blob/main/src/main/java/org/jlab/hpdf/cli/Lbadm.java) as a reference usage)**.
- `validateServer` is a boolean flag, indicating whether server certificate should be validated when talking to the control plane over gRPC. Generally expected to be set to `true` in production.
- `useHostAddress` is a boolean flag, if true specifies that the grpc calls should prefer using ip address to host name.
- `sslCredOpts` is an array of size 3 containing SSL Credentials options (server root certs, client key and client cert in this order). This is used if the EjfatURI object has `ejfats://` schema (as opposed to `ejfat://`), indicating the required use of TLS/SSL. Depending on the origin of the server certificate used by the control plane different options are supported in this case:
    - Server certificate is issued by a trusted Certificate Authority whose cert is among well known trust roots contained in the SSL library. In this case `validateServer` should be set to `true` and the first constructor should be used. 
    - Server certificate is issued by a private Certificate Authority, CA certificate is available (this also applies to self-signed server certs if they are available). In this case the CA or self-signed server certificate can be loaded using `sslCredOpts` parameter which will read the PEM encoded certificate. `validateServer` should be set to `true`. This will allow to validate server certificate against this root certificate.
    - Server certificate is self-signed and not available or issued by a private CA whose CA certificate is not available. In this case it is recommended to set `validateServer` to false and use default `opts`. This will cause the code to skip certificate validation alltogether (not something that is recommended to be used in production).
- `sslCredOptsFromFile` if true signifies that the values in `sslCredOpts` are paths to the certificate.

### `Segmenter.java`

Wrapper class for `e2sar::Segmenter`, which implements Segmentation of the event buffers and background communication with the control plane using Sync UDP packets. There are 3 constructors:
```java
public Segmenter(EjfatURI dpUri, int dataId, long eventSrcId, SegmenterFlags sFlags) throws E2sarNativeException;
public Segmenter(EjfatURI dpUri, int dataId, long eventSrcId, String iniFile) throws E2sarNativeException; // SegmneterFlags from ini file
public Segmenter(EjfatURI dpUri, int dataId, long eventSrcId) throws E2sarNativeException // sane defaults for SegmenterFlags
```

Where:
- `dpUri` is an EjfatUri object initialized for sender with sync address and data address(es). **The `uri` is copied internally (not by reference), so you would have to free the EjfatUri instance created yourself**.
- `dataId` can e.g. be a channel id of the detector. This is the value applied to all event buffers sent using this `Segmenter`, unless overridden in send calls (more discussion below)
- `eventSrcId` is a unique identifier of an individual LB packet transmitting host/daq, internally unsigned 32-bit (long needs to be used here because no unsigned types) to accommodate IP addresses more easily, carried in Sync header
- `sflags` - SegmenterFlags is discussed below


#### Sending Data

Before sending data the user must invoke `openAndStart()` method of the `Segmenter` object to start the threads and open the sockets. 

Only DirectByteBuffers are supported to reduce copying between Java and C++. Event buffers can be segmented and sent out using one of two calls:
A blocking 'immediate send' call:

```c++
public void sendEventDirect(ByteBuffer buffer, long eventNumber, int dataId, int entropy) throws E2sarNativeException;
```

or non-blocking 'delayed send' call:

```c++
public void addToSendQueueDirect(ByteBuffer buffer, long eventNumber, int dataId, int entropy) throws E2sarNativeException
```

The parameters are the direct ByteBuffer, event number, dataId and entropy. If event number is 0, `Segmenter` uses an internal monotonically increasing 64-bit counter. If dataId is 0, the dataId passed in the constructor will be used. If the entropy is 0 it will be randomly generated.

No explicit memory management is needed for the non-blocking call. Internally the native code creates a [Global Reference](https://docs.oracle.com/en/java/javase/17/docs/specs/jni/functions.html#global-and-local-references) before calling the native addToSendQueue and once the event buffer is sent a callback function is called to delete the global reference created.

### `Reassembler.java`

Reassembler has two types of constructors,
```java
public Reassembler(EjfatURI dpUri, InetAddress ipAddress, int startingPort,  List<Integer> cpuCoreList, ReassemblerFlags rFlags) throws E2sarNativeException;
public Reassembler(EjfatURI dpUri, InetAddress ipAddress, int startingPort, int numReceiveThreads, ReassemblerFlags rFlags) throws E2sarNativeException;
```

Both these constructors have 2 other variants like Segmenter, one with default ReassemblerFlags and one with String iniPath.

The former allows the user to specify the number of receive threads, while the latter allows to indicate ids of the cores to bind each thread to (the number of threads will be equal to the length of the list). The latter approach is useful for NUMA optimization - user should determine which NUMA domains the receive NIC is bound to, then determine which cores are connected to this NUMA domain and provide a subset of those core IDs in this call. 

The number of threads indirectly relates to the number of UDP ports that will be open for listening for incoming event segments. Load Balancer always operates on powers of 2 numbers of ports (hardware limitation), thus if e.g. a user selects 7 threads (or, equivalently, cores), the number of open ports will be 8 (2^3), and 6 threads will listen to 1 port each, while 1 thread will listen to 2. 

It is possible to override this computation and directly set the number of listening ports (rather the power of 2 that determines it), by setting `ReassemblerFlags.portRange` to a value between 0 and 14. In this case the ports will be evenly spread among available threads. If the computed number of ports is too low for the number of threads indicated, some threads will remain idle.

#### Receiving Data

`Reassembler` provides `registerWorker()` which will register itself with the LB. Similarly `deregisterWorker()` is available if any exception occurs to allows users to deregister this worker.

Before receiving data the user must invoke `openAndStart()` method of the `Reassembler` object, which starts the threads and opens the sockets.

Two calls allow user to receive reassembled event buffers: 

```java 
Optional<ReassembledEvent> recvEvent(long waitMs)
```

(blocking) and

```java
Optional<ReassembledEvent> getEvent()
```
(non-blocking, returns `ReassembledEvent` or `Optional.empty()` if queue was empty). ReassembledEvent contains - public ByteBuffer byteBuffer, public long eventNum, public int dataId;

#### Memory management of Reassembler

**The ByteBuffer is a Direct ByteBuffer dynamically allocated in native code. This must be freed after use by calling the function `freeDirectBytebBuffer(ReassembledEvent event)` otherwise there will be memory leaks**

## `org.jlab.hpdf.messages` classes

The classes in this package are used by the C++ wrapper to send messages back to Java. They are instantiated in native code and all the fields are public to allow easy access (Could maybe change it to private and add getter() fields)

- `LBOverview.java` - This class is instantiated when a native call to `LbManager.getOverview()` is made. 
- `LBStatus.java` - This class is instantiated when a native call to `LbManager.getStatus()` is made. 
- `WorkerStatus.java` - This class in instantiated when a native call to `LbManager.getOverview()` or `LbManager.getStatus()` is made.
- `SendStats.java` - This class is instantiated when a native call to `Segmenter.getSendStats()` is made.
- `SyncStats.java` - This class is instantiated when a native call to `Segmenter.getSyncStats()` is made.
- `ReassembledEvent.java` - This class in instantiated when a native call to `Reassembler.getEvent()` or `Reassembler.recvEvent()` is made.
- `LostEvent.java` - This class is instantiated when a native call to `Reassembler.getLostEvent()` is made. 

## Freeing `org.jlab.hpdf.*` Classes

As mentioned above these classes maintain state by storing a pointer to the native object in a `private long nativeXXfield`. To free this you must call `public void free()` before it goes out of scope. Since java does not guarantee finalizer execution, users must remember to call free() on the object. The implementation of this is left to the User. Some possible solutions:

- Extend these Classes and implement [AutoClosable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/AutoCloseable.html)
- Create a [Cleaner](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/ref/Cleaner.html) to monitor these objects and free.
- Add a [shutdown hook](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Runtime.html) to free resources. 

## Some other considerations for future development
- Java does not have unsigned types. A lot of the native code use unsigned 32 bit integers or unsigned 64 bit integers. To handle unsigned 32-bit you could just use `long` fields. For unsigned 64-bits it is a bit tricky, you could use BigInteger but that would be extra computation or you would have to treat negative numbers in java as the 2's complement value.



