# Application Data-Class Sharing
This JEP extends the existing Class-Data Sharing (“CDS”) feature for allowing application classes to be placed in the shared archive in order to improve startup and footprint.

# Parallel Full GC for G1
* `It improves G1 worst-case latencies by making the full GC parallel.`

# Garbage Collector Interface
It will improve the source code isolation of different garbage collectors by introducing a clean garbage collector (GC) interface.

# Consolidate the JDK Forest into a Single Repository
It will combine the numerous repositories of the JDK forest into a single repository to simplify and streamline development.

# Local-Variable Type Inference
It will enhance the Java Language to extend type inference to declarations of local variables with initializers and also introduces var to Java, something that is common in other languages.

# Remove the Native-Header Generator Tool
It will remove the javah tool from the JDK, since it has been superseded by superior functionality in javac.

# Thread-Local Handshakes
* `It introduces a way to execute a callback on threads without performing a global VM safepoint. Makes it both possible and cheap to stop individual threads and not just all threads or none.`

# Time-Based Release Versioning
It revises the version-string scheme of the Java SE Platform and the JDK, and related versioning information, for present and future time-based release models.

# Root Certificates
It provides a default set of root Certification Authority (CA) certificates in the JDK.

# Heap Allocation on Alternative Memory Devices
It enables the HotSpot VM to allocate the Java object heap on an alternative memory device, such as an NV-DIMM, specified by the user.

# Experimental Java-Based JIT Compiler
It enables the Java-based JIT compiler, Graal, to be used as an experimental JIT compiler on the Linux/x64 platform.

# Additional Unicode Language-Tag Extensions
It will enhance the java.util.Locale and related APIs to implement additional Unicode extensions of BCP 47 language tags.

