This page describes the analyzers that come with coderadar and the metrics they produce

| Metric name   | Description   | Aggregation | Analyzer
| --------------|---------------|---------|-------
| coderadar:size:loc:&lt;LANGUAGE&gt;           | Physical Lines of code including empty lines and comments. | SUM | org.wickedsource.coderadar.analyzer.loc.LocAnalyzerPlugin
| coderadar:size:sloc:&lt;LANGUAGE&gt;          | Lines of code without empty lines and comments | SUM | org.wickedsource.coderadar.analyzer.loc.LocAnalyzerPlugin
| coderadar:size:cloc:&lt;LANGUAGE&gt;          | Comment lines of code. | SUM | org.wickedsource.coderadar.analyzer.loc.LocAnalyzerPlugin
| coderadar:size:eloc:&lt;LANGUAGE&gt;          | Effective Lines of Code (SLOC without "header" and "footer" lines like single braces or import statements) | SUM | org.wickedsource.coderadar.analyzer.loc.LocAnalyzerPlugin
| coderadar:size:elocPerMethod:java | Effective Lines of Code per Method | AVG | to be done
| coderadar:size:elocPerClass:java  | Effective Lines of Code per Method | AVG | to be done
| coderadar:size:methodsPerClass:java | Number of methods per class | AVG | to be done
