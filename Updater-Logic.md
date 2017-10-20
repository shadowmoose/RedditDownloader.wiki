_A few people may find the updater process used here interesting. It's pretty simple, so here's a run-through:_

The updater queries Github's API for this repository, and gets the most recent release version. If the newest version doesn't match the internal version of the program, it then makes a second query to look up the aggregate file differences between versions.

* Query the difference between release version and current_version, and run through the logic below for each file in 'files'
	
  * [Demo Query Link](https://api.github.com/repos/shadowmoose/RedditDownloader/compare/700994aecf9066bea2656873e90001b7356f1a14...1d6dea2f3a7d1165f09346020cf8cb268ccda801)

* Each file object has a 'status' field, to determine what overall has changed since the supplied earlier version.

  * The direct download URLs for each file are located in 'raw_url' of each file object.

### File Status:

* **renamed:**  change existing file 'previous_filename' into 'filename'
* **modified:** redownload
* **added:**    download
* **removed:**  delete 'filename'
