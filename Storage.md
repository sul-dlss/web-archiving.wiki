This document discusses storage organization for Web Archiving:

- [WARC data files](https://github.com/sul-dlss/web-archiving/wiki/Storage#storage-for-warc-data-files)
- [CDX index files](https://github.com/sul-dlss/web-archiving/wiki/Storage#storage-for-cdx-index-files)

# Storage Organization

- `/was_unaccessioned_data/` - NFS mount
  - `app/` - has some JAR files, see Issue [#21](https://github.com/sul-dlss/web-archiving/issues/21)
  - `data/`
    - `collections/` - contains WARC files
    - `indices/` - contains CDX files
      - `cdx/` - contains master `index.cdx` file
      - `cdx_backup/` - ???
      - `cdx_working/` - contains pipeline CDX data per druid
      - `path/` - contains master `path-index.txt` file
      - `path_working/` - contains pipeline path data per druid
    - `tmp/`

- `/was_unaccessioned_data` - NFS mount (note that "stage" means staging data, not our "stage" environment)
  - `app/` - has some JAR files, see Issue [#21](https://github.com/sul-dlss/web-archiving/issues/21)
  - `jobs/` - Holds Heritrix output
  - `lockss/` - from one-time project, may not be needed anymore
  - `seed/` - ???
  - `tmp/`

The `wayback*`, `sul-robots*` (for common-accessioning), and `was-robots*` VMs both mount `/web-archiving-stacks`.
Only the was-robots* VMs mount `/was_unaccessioned_data`.

# Storage for WARC data files

In December 2016, we developed several proposals for how we can increase the storage of the WARC files.  See [Storage Expansion Proposal](https://github.com/sul-dlss/web-archiving/wiki/Storage-Expansion-Proposal)

# Storage for CDX index files

## AGREED: Isolate index files

We will implement a decidated NFS mount partition for the indices (see Issue [#22](https://github.com/sul-dlss/web-archiving/issues/22)), thus we will have a new 1TB NFS mount:

- `/web-archiving-stacks/data/indices`

This will not improve performance significantly, but it will improve the organization and keep the partition distinct (and ignorant) for the shared storage plan in (A). Because the sort/merge operation is heavily sequential scans of the disk, implementing faster SSD disks won't improve performance that much over Hybrid or HDD disks. On the read side, SSD disks would be faster, but speeding up the OpenWayback interface isn't in scope.

#### Costs

- This is systeam work with no changes to the application-level.