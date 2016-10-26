This page describes the analyzers that come with coderadar and the metrics they produce

# Lines of Code Metrics
The following Lines of code metrics are provided by ***org.wickedsource.coderadar.analyzer.loc.LocAnalyzerPlugin***. The Lines of Code analyzer is built to eventually support multiple programming languages, however it currently only supports Java. Other languages have yet to be added. The language is part of the metric name, see placeholder &lt;LANGUAGE&gt; below.

| Metric name   | Description   | Aggregation
| --------------|---------------|---------
| coderadar:size:loc:&lt;LANGUAGE&gt;           | Physical Lines of code including empty lines and comments. | SUM 
| coderadar:size:sloc:&lt;LANGUAGE&gt;          | Lines of code without empty lines and comments | SUM 
| coderadar:size:cloc:&lt;LANGUAGE&gt;          | Comment lines of code. | SUM 
| coderadar:size:eloc:&lt;LANGUAGE&gt;          | Effective Lines of Code (SLOC without "header" and "footer" lines like single braces or import statements) | SUM 

# Checkstyle Violations
The analyzer plugin org.wickedsource.coderadar.analyzer.checkstyle.CheckstyleSourceCodeFileAnalyzerPlugin runs checkstyle over the source code files and creates metric values for each checkstyle violation. You can define which checkstyle violations to count by providing a checkstyle configuration file (see [here](http://thombergs.github.io/coderadar/1.0.0-SNAPSHOT/docs/restapi.html#_uploading_an_analyzer_configuration_file)). This configuration file should conform to checkstyles configuration file format. 

All metrics produced by this analyzer plugin follow the naming convention 
```checkstyle:<VIOLATION_ID>``` 
where VIOLATION_ID is the name of the violation that checkstyle uses.
