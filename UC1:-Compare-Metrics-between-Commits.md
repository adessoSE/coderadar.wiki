# Input:
* a date range
* a set of selected metrics

# Output:
The system loads the selected metric values of the first and last commit within the specified date range. The following information is displayed for each selected metric:
* the name of the metric
* the description of the metric (may be hidden by default, i.e. behind a button or popover)
* value of the metric at the time of the last commit
* change of the metric from the first commit to the last (i.e. "+103" or "-2.5%")
* an indicator if the change was positive or negative respecting the semantic of the metric
* a "trend chart" displaying the value of the metric over the latest x (i.e. the latest 5) commits from the last commit backwards