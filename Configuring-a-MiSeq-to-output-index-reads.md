The default MiSeq Reporter settings do not generate index (I1, I2) reads. This feature can be enabled by adding the line 

```xml
<add key="CreateFastqForIndexReads" value="1"> 
```

to the Miseq Reporter.exe.config file located in the Miseq Reporter installation folder, C:\Illumina\MiSeqReporter by default. For example:


```xml
<appSettings>
    ... [LEAVE EXISTING LINES UNCHANGED] ...
    <add key="CreateFastqForIndexReads" value="1"> 
</appSettings>
```

See page 29 of the Miseq Reporter User Guide for further instructions.
