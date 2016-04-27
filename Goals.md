# Ease of use
It should be easy to analyze source code and view the results with coderadar. Minimal configuration.

# Incremental analysis
Source code analysis needs time and processing resources. For each commit in a VCS analysis runs only on those files that actually have changed. 

# Refactoring support
Coderadar should be able to interpret VCS metadata to recognize which files have been renamed or moved and not treat a renamed/moved file as a new one and thus distort source code metrics.