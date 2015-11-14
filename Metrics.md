This page gives an overview of metrics that can be or might someday be supported by coderadar.

# File Metrics
File Metrics are metrics that describe a single source code file.

| Metric name   | Description   | Comment 
| --------------|---------------|--------
| Lines of Code | Lines of Code for each programming language and aggregated over all languages. |
| Checkstyle Violations | One metric for each checkstyle violation (Java). |
| Findbugs Violations | One metric for each Findbugs violation | Findbugs operates on bytecode not on source files!|
| No. of changes | Total number of changes of a file |

# Derived File Metrics
Derived Metrics are metrics that are calculated out of other metrics.

| Metric name   | Description   | Comment 
| --------------|---------------|--------
| No. of changes per day/week/month | Average No. of changes of a file per day/week/month | Can only be calculated between two commits: (No. of changes at commit 2 - No. of changes at commit 1) / time unit#
| No. of changes in commit range | Number of changes of a file between two commits | Can only be calculated between two commits: (No. of changes at commit 2 - No. of changes at commit 1)


 
