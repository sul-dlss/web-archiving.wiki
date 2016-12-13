## Workflows

See the [developer documentation in Consul](https://consul.stanford.edu/display/WARC/Web+Archiving+Development+Documentation) for the details on our workflows.

## (A) Proposal to make CDX merge step asynchronous

Currently, for every item (druid) we have to merge the CDX files from the item's WARC files into a single master CDX index file. This master index file is very large (>100GB) and the step take a significant amount of time.

The proposal is to implement the merge as an asynchronous process so the current `cdx-merge-sort-publish` step simply leaves the needed CDX files for the item in the `cdx_working/` folder and indicates to the asynchoronous process that those CDX files need merging. Then a cron job will perform the merge on a daily basis.

The implications on SWAP (OpenWayback) is that new items will only be visible in daily batches.

#### Open questions

- The `cdx_working/` folder currently is *HUGE* (~300GB). We will need to clean that up, and/or be specific about where the CDX files that the merge step needs to work on are located.