This page gives an overview of metrics that can be or might someday be supported by coderadar.

# File Metrics
File Metrics are metrics that describe a single source code file.

| Metric name   | Description   | Comment 
| --------------|---------------|--------
| Lines of Code | Lines of Code for each programming language and aggregated over all languages. |
| Checkstyle Violations | One metric for each checkstyle violation (Java). |
| Findbugs Violations | One metric for each Findbugs violation | Findbugs operates on bytecode not on source files!|
| No. of changes | Total number of changes of a file |
| Nested Blocks 4+/5+/6+ ... | Number of Blocks at given nested level or above |
| No. of Committers | Number of people who touched a file | Only valid between two commits!
| Cyclomatic complexity | 


# Derived File Metrics
Derived Metrics are metrics that are calculated out of other metrics.

| Metric name   | Description   | Comment 
| --------------|---------------|--------
| No. of changes per day/week/month | Average No. of changes of a file per day/week/month | Can only be calculated between two commits: (No. of changes at commit 2 - No. of changes at commit 1) / time unit#
| No. of changes in commit range | Number of changes of a file between two commits | Can only be calculated between two commits: (No. of changes at commit 2 - No. of changes at commit 1)
| Days/Weeks/Months with changes | Number of Days/Weeks/Months in which at least one change was made to a file
| Weighted Nested Blocks | Combines Nested Blocks 4+/5+/6+ ... each with a weight (4, 5, 6, ...) to make a single complexity metric
|



 
