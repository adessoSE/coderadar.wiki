## 2017/02/26 
* ran test on coderadar
* PostgresSQL database
* added indices

|Metric                                                      | Max value during test    |
|------------------------------------------------------------| -------------------------|
|org.wickedsource.coderadar.job.scan.commit.CommitMetadataScanner.commits.oneMinuteRate| 6,268518                 |
|org.wickedsource.coderadar.job.JobLogger.conflicts.oneMinuteRate| 0,000000                 |
|org.wickedsource.coderadar.job.JobLogger.failed.oneMinuteRate| 0,000000                 |
|org.wickedsource.coderadar.job.associate.CommitToFileAssociator.commits.oneMinuteRate| 2,447145                 |
|org.wickedsource.coderadar.job.analyze.CommitAnalyzer.commits.oneMinuteRate| 1,064863                 |
|org.wickedsource.coderadar.job.associate.CommitToFileAssociator.files.oneMinuteRate| 858,990533               |
|org.wickedsource.coderadar.job.scan.file.FileMetadataScanner.commits.oneMinuteRate| 2,176675                 |
|org.wickedsource.coderadar.job.JobLogger.finished.oneMinuteRate| 2,172773                 |
|org.wickedsource.coderadar.job.scan.file.FileMetadataScanner.files.oneMinuteRate| 38,039473                |
|org.wickedsource.coderadar.job.analyze.CommitAnalyzer.files.oneMinuteRate| 5,752549                 |

## 2017/02/12 ([Commit a5bc55](https://github.com/reflectoring/coderadar/commit/a5bc55f1086ccdcb937167baba83c433f713db3c))
* ran test on coderadar project itself
* Postgresql database
* played Rocket League on the computer at the same time... ;)

|Metric                                                      | Max value during test|
|------------------------------------------------------------|----------------------|
|coderadar.CommitToFileAssociator.files.oneMinuteRate        | 824,991869          |
|coderadar.CommitAnalyzer.commits.oneMinuteRate              | 0,938896            |
|coderadar.CommitAnalyzer.files.oneMinuteRate                | 5,539337            |
|coderadar.CommitToFileAssociator.commits.oneMinuteRate      | 2,392377            |
|coderadar.FileMetadataScanner.commits.oneMinuteRate         | 2,195601            |
|coderadar.FileMetadataScanner.files.oneMinuteRate           | 37,721555           |
|coderadar.CommitMetaDataScanner.commits.oneMinuteRate       | 6,204553            |

