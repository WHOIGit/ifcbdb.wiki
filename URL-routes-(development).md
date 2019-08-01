#### Timeline mode

endpoint: `/timeline`

params:
* `dataset` = name of dataset
* `tags` = comma-delimited list of tag names (case insensitive)
* `bin` = id of bin

All parameters optional.

Specifying a bin shows the timeline with that bin selected.

Specifying a combination of query parameters that result in a zero-length timeline should result in a message that no bins match the criteria.

#### Bin mode

endpoint: `/bin`

params:
* `bin` = id of bin (required)
* `dataset` = dataset name (optional)

Specifying a dataset modifies the breadcrumbs so that you can get to timeline mode showing the dataset with the bin selected.

(Navigating to a tag timeline would be done by clicking on a displayed tag)

#### Image mode

endpoint: `/image`

params:
* `bin` = id of bin (required)
* `image` = ROI number (required)
* `dataset` = dataset name (optional)

Specifying a dataset modifies the breadcrumbs so that navigating back to the bin goes to `/bin?bin=xxx&dataset=yyy`