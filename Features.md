### IFCB dashboard features as of 8/30/2019

#### Features of existing dashboard that the new dashboard implements

* Timeline view
* Mosaics
* Image page
* Display of blobs/outlines
* Metrics
* Tags/comments
* Plotting including plotting features
* Skipping / unskipping
* User management
* Access to raw data / products
* Configuration of datasets including data and product directories
* Basic qa/qc during accession

#### New features

* Timeline supports resolutions other than day, and metrics other than data volume
  * ml_analyzed
  * number of images
  * number of triggers
  * temperature
  * humidity
* Filter timeline by dataset, tags, instrument
* Geospatial search and mapping
* Share links without having to copy them from the address bar
* Mobile-friendly for use on phones and tablets
* Supports selected "legacy" URLs for backwards compatibility
* Full metadata extraction during accession including ml_analyzed
* Bulk metadata import including
  * lat/lon/depth
  * tags and comments
  * corrected timestamps
* Faster mosaics
* User feedback showing progress during accession
* Configuring instrument connection parameters including IP address, share name, and password
* Installed using Docker

#### Planned features

* Web-based upload of bulk metadata CSVs
* Showing cruise tracks and other geospatial information on the geo search map
* Laptop install and offline mapping
* Transferring data from live instrument
* Import/export
* Import from old version of dashboard