# Process:
1. Download all existing files (as it already does) from the github manifest
2. Pull the difference between release version and current_version, and run through the logic below for each file in 'files'
	
[Demo Query Link](https://api.github.com/repos/shadowmoose/RedditDownloader/compare/700994aecf9066bea2656873e90001b7356f1a14...1d6dea2f3a7d1165f09346020cf8cb268ccda801)

Download URLs for each file are located in 'raw_url' of each file object.

* renamed:  change existing file 'previous_filename' into 'filename'
* modified: redownload
* added:    download
* removed:  delete 'filename'
