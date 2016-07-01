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

### Timestamps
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
