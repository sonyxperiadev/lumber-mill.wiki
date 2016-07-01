# Core Module

First, do a static import of the functions from the Core module.

```groovy
import static lumbermill.Core.*
```

All built in functions have the same ... so they are *always* used with flatMap().

```java
public <E extends Event> static Func1<E, <Observable<E>> factoryFunction();
```
So you always use it like

```groovy
observable.flatMap (
    factoryFunction()
)
```


###Basics

```groovy
// Remove one or more fields
remove ('field1','field2','fieldN')

// Rename a field
rename ( from: 'field1', to: 'field2')

// copy a field
copy ( from: 'field1', to: 'field2')

// add a field with different types
addField ( 'field1', 'string')
addField ( 'field1', 1)
addField ( 'field1', 1L)
addField ( 'field1', 1.2)
addField ( 'field1', 1.2d)
addField ( 'field1', true)
```
#### Console

Debug by printing to standard out is *done with doOnNext()* and by using
the console object.

```groovy
observable.doOnNext( console.stdout() )
```

#### Base64
Base64 encoding/decoding of an event.

```groovy
base64.encode()

base64.decode()
```

#### File operations
Read each line of a file

```groovy
file.lines (
   file: 'fileName', // Supports patterns
   codec: Codecs.BYTES, // Optional, defaults to Codecs.TEXT_TO_JSON
)
```

#### Fingerprint (checksum)
Adds a fingerprint based on either the complete payload or based on on or more fields (supports pattern).

It is up to the user to create the source string to be used as fingerprint.
Best practice to separate each 'word' with a char, like a pipe (|) char to prevent
any unexpected behaviour. Read more at https://github.com/google/guava/wiki/HashingExplained.

```groovy
fingerprint.md5 ('{@timestamp}|{message}')

// From raw payload
fingerprint.md5()

```

#### Compression
Support for gzip and zlib.

**Zlib support for file compression/decompression is not finished, only for event contents**
```groovy
// Compress a file
gzip.compress (
    file: 'fileName', // Supports pattern
    output_field: 'reference_to_compressed_file' // Optional, defaults to gzip_path_compressed
)

// Decompress a file
gzip.decompress (
    file: 'fileName', // Supports pattern
    output_field: 'reference_to_decompressed_file' // Optional, defaults to gzip_path_decompressed
)

// Decompress a payload
gzip.decompress()
zlib.decompress()

// Compress a payload
gzip.compress()
zlib.compress()
```

#### Timestamps
Helps out converting different times to logstash compatible @timestamp:ISO_8601.

```groovy
// Add timestamp field now
timestampNow()

// Timestamp from @timestamp that contains time in seconds into @timestamp
timestampFromSecs()

// Timestamp from a field that contains time in seconds into @timestamp
timestampFromSecs('fieldWithTime')

// Timestamp from a field that contains time in seconds into another field
timestampFromSecs('fieldWithTime', 'targetFieldWithTime')

// Timestamp from @timestamp that contains time in millis into @timestamp
timestampFromMs()

// Timestamp from a field that contains time in millis into @timestamp
timestampFromMs('fieldWithTime')

// Timestamp from a field that contains time in millis into another field
timestampFromMs('fieldWithTime', 'targetFieldWithTime')
```

### Conditionals
Currently, the support for conditionals is limited but it is WIP.
It is currently done by using one of the compute* methods.

The conditional functions can:
* return a function
* invoke a function 
* invoke multiple functions

#### Existing conditional functions

```groovy
// Execute If a tag exists
computeIfTagExists ('tagName');

// Execute If a tag does not exists
computeIfTagIsAbsent ('tagName');

// Execute If a regex match a field
computeIfMatch ('message', '<regex>');

// Execute If a regex does not match a field
computeIfNotMatch ('message', '<regex>');

// Execute If a field exists
computeIfExists('fieldName')

//Execute if a field does not exist
computeIfAbsent('fieldName')
```

#### Conditional Samples

We will use the same function in all samples but the rule applies for any of them.

```groovy
// Invokes a function
computeIfAbsent('fingerprint') {
    fingerprint.md5()
}


```

### Json
