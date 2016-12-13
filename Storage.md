## Storage Organization

- `/web-archiving-stacks/` - NFS mount
  - `app/` - has some JAR files, not sure if used ???
  - `data/`
    - `collections/` - contains WARC files
    - `indices/` - contains CDX files
      - `cdx/` - contains master `index.cdx` file
      - `cdx_backup/` - ???
      - `cdx_working/` - contains pipeline CDX data per druid
      - `path/` - contains master `path-index.txt` file
      - `path_working/` - contains pipeline path data per druid
    - `tmp/`

- `/web-archiving-stage` - NFS mount (note that "stage" means staging data, not our "stage" environment)
  - `app/` - has some JAR files, not sure if used ???
  - `jobs/` - Holds Heritrix output
  - `lockss/` - ???
  - `seed/` - ???
  - `tmp/`

The `wayback*` and `was-robots*` VMs both mount `/web-archiving-stacks`.

#### Open questions

- Do we need to cleanout `cdx_working/` and `path_working/`?
- Do only the was-robots* VMs mount `/web-archiving-stage`?
- Do we need the `app/` folders? There's code in there but not clear whether it's used

# Proposals for development

## (A) Proposal to extend WARC file storage

We will implement a storage plan that uses relatively small (~10TB) NFS mounts that, as a collection, will hold all the WARC files.

- `/web-archiving-stacks-01/data`
- `/web-archiving-stacks-02/data`
- `/web-archiving-stacks-03/data`
- ...

The implications of this is that the `path-index.txt` file which maps WARC files into file system locations will need to accomodate the multiple partitions. Also the common-accessioning shelving mechanism will need to accomodate the multiple partitions, as will any other robot code that reads from the web archiving stacks.

The application logic that does the CRUD operations for this scheme will be implemented as an open-source Ruby gem so that it may be shared with other projects. We will follow the logic in the SDR preservation core code (specifically, [Moab's `StorageRepository`](https://github.com/sul-dlss/moab-versioning/blob/master/lib/moab/storage_repository.rb#L22)), that is, roughly:

 - config: list all partitions in the repository
 - create: use last partition (assumed to have free space)
 - read: use a key and probe each partition to locate the key (as a top-level folder)
 - update: find the folder, and update in place (assumes to have free space)
 - delete: find the folder, and delete in place

Over time, when space is needed, we will:

 - create the new partition
 - update the configuration to list that storage partition in the repository
 - restart applications

The guidelines from SDR is to add another partition when the latest partition is at 75% capacity. This allows for updates in place.

#### Open questions

- Do we want to rename the `/web-archiving-stacks` to `/web-archiving-stacks-01`? It will involve updating the `path-index.txt` file.
- Are there existing Ruby gems that deal with sharding files that we can reuse?
- Are there ANY other applications that need read or read/write access to the stacks?
- Do we ever need to update/delete files in the stacks?

## (B) Proposal to improve CDX file storage

We will implement a decidated partition for the indices (see SAR-3338), thus we will have a new 1TB NFS mount:

- `/web-archiving-stacks/data/indices`

This will not improve performance significantly, but it will improve the organization and keep the partition distinct (and ignorant) for the shared storage plan in (A). Because the sort/merge operation is heavily sequential scans of the disk, implementing faster SSD disks won't improve performance that much over Hybrid or HDD disks. On the read side, SSD disks would be faster, but speeding up the OpenWayback interface isn't in scope.

## (C) Proposal to split CDX files by collection

OpenWayback has a [`WatchedCDXSource` facility](https://github.com/iipc/openwayback/wiki/WatchedCDXSource:-Dynamically-Adding-CDX-Indexes) for dynamically monitoring a folder for multiple CDX files. Rather than one big CDX file, we will implement several smaller CDX files partitioned by collection druid.

There are currently 26 collections and we don't anticipate it growing more than a few hundred. Here are all the accessioned collections as of 12/12/16:

```
bp350ns9783 cr827qv5481 ct981gp6651 dd229dt6421 fj976ng3949 jr020vk9176
jr718nx9401 jt898xc8096 kb263cw9779 kh149kf8484 kz219qj4741 mk656nf8485
mm553tf6423 nd454jc5512 ny668qj7064 pr667nx7047 qc398by6897 qf441zz1840
rt529ft9258 tf197ww0897 tr960gh0976 wk956yb8565 wx013sp9826 xq062nv6119
xs048zp7815 zh439hc0988
```

#### Open questions

- How much slower will SWAP be having to search through O(10) CDX files?
- How much do we expect the number of collections to grow?
- Is the data distribution sufficiently normal? Or will we just have a few really big files and the rest small?

## (D) Proposal to split CDX files by "log"-date

This is an [idea from the openwayback-dev mailing list](https://groups.google.com/forum/#!topic/openwayback-dev/u0Iu21AdnIc). Rather than collections as in (C), we'd partition by date, e.g.,:

- Layer 0 - today's index
- Layer 1 - this month's index
- Layer 2 - this year's index
- Layer 3 - the rest of the index

This has the benefit of making all search queries use no more than 4 CDX files. This will require, however, more sophisticated management of the index files. That can be mitigated by using an existing database tool with log-structured merge-tree support (e.g., RocksDB) -- basically, something that can roll up the data from 0 -> 1 -> 2 -> 3.

#### Open questions

- How would we implement the data rollup?