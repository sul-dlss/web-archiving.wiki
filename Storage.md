This document discusses storage organization for Web Archiving, and has proposals for development to improve the storage for:

- [WARC data files](https://github.com/sul-dlss/web-archiving/wiki/Storage#storage-for-warc-data-files)
- [CDX index files](https://github.com/sul-dlss/web-archiving/wiki/Storage#storage-for-cdx-index-files)

# Storage Organization

- `/web-archiving-stacks/` - NFS mount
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

- `/web-archiving-stage` - NFS mount (note that "stage" means staging data, not our "stage" environment)
  - `app/` - has some JAR files, see Issue [#21](https://github.com/sul-dlss/web-archiving/issues/21)
  - `jobs/` - Holds Heritrix output
  - `lockss/` - from one-time project, may not be needed anymore
  - `seed/` - ???
  - `tmp/`

The `wayback*`, `sul-robots*` (for common-accessioning), and `was-robots*` VMs both mount `/web-archiving-stacks`.
Only the was-robots* VMs mount `/web-archiving-stage`.

# Storage for WARC data files

In December 2016, we developed several proposals for how we can increase the storage of the WARC files. Currently we have 200k WARC files taking ~25TB on a single NFS mount (namely, `/web-archiving-stacks/data/collections`), the content is expected to grow at ~5TB a year. The current implementation hardcodes or configures the location of the stacks as a single directory. We've verified with systeam that we currently have a limitation on our NFS mounts of 100 TB per mount.

It's important to note that DOR stacks has a similar problem with the current limits of network volumes maxing out at 100 TB per mount. SDR also has this problem and they developed custom (i.e., not reusable) application-level code to implement a scheme similar to (A) below.

There may be other applications that need more than 50TB of storage, and we try to weigh the costs of developing a solution at the application-level vs. the system-level.

## (A) Sequential multi-volume storage at application-level

This proposal would implement a storage plan at the application-layer that uses relatively small (~10TB) NFS mounts that, as a collection, will hold all the WARC files.

- `/web-archiving-stacks/data/disk01`
- `/web-archiving-stacks/data/disk02`
- `/web-archiving-stacks/data/disk03`
- ...

The implications of this is that the `path-index.txt` file which maps WARC files into file system locations will need to accomodate the multiple partitions. Also the common-accessioning shelving mechanism will need to accomodate the multiple partitions, as will any other robot code that reads from the web archiving stacks.

#### Application logic

The application logic that does the CRUD operations for this scheme will be implemented as an open-source Ruby gem so that it may be shared with other projects. We will follow the logic in the SDR preservation core code (specifically, [Moab's `StorageRepository`](https://github.com/sul-dlss/moab-versioning/blob/master/lib/moab/storage_repository.rb#L22)), that is, roughly:

 - **config**: list all partitions in the repository
 - **create**: use last partition (*assumes* to have free space)
 - **find**: use a key and probe each partition to locate the key (as a top-level folder)
 - **update**: find the folder, and update in place (*assumes* to have free space)
 - **delete**: find the folder, and delete in place

Over time, when space is needed, we would:

1. create the new partition
2. update the configuration to list that storage partition in the repository
3. restart applications

The guidelines from SDR is to add another partition when the latest partition is at 75% capacity. This allows for updates in place.

#### DOR shelving

Note that DOR's common-accessioning's `shelve` step [uses `contentMetadata` XML](https://github.com/sul-dlss/dor-services/blob/master/lib/dor/models/concerns/shelvable.rb#L44-L54) to determine where to shelve the item (it does it by collection druid and then item druid). This is hardcoded in two XSLT files -- one for [public](https://github.com/sul-dlss/was_robot_suite/blob/master/template/wasCrawlPreassembly/contentMetadata_public.xslt#L7-L9) and another for [dark](https://github.com/sul-dlss/was_robot_suite/blob/master/template/wasCrawlPreassembly/contentMetadata_dark.xslt#L7-L9).

An example of the content metadata:

```xml
<contentMetadata type="file" stacks="/web-archiving-stacks/data/collections/kh149kf8484" id="druid:pf139tj8228">
 ...
</contentMetadata>
```

and a snippet from the XSLT:

```xml
     <xsl:attribute name="stacks">
        <xsl:value-of select="concat('/web-archiving-stacks/data/collections/',collectionId)"/>
     </xsl:attribute>
```

#### Costs

- This is a custom application-level solution that requires a non-trivial amount of developer effort.
- The implementation may not be reusable for other and/or future applications. It would be extra cost for us to design and develop a more generic solution at the application-level as other applications, like stacks and SDR, have differing requirements.
- There are several limitations to this approach, such as hardcoding data locations in `contentMetadata`, which may make moving to a different implementation later more difficult.

#### Open questions

- Do we want to rename the `/web-archiving-stacks/data/` to `/web-archiving-stacks/data/disk01/`? It will involve updating the `path-index.txt` file, and remediating the DOR objects if we want to have the `contentMetadata/@stacks` metadata correct.
- Are there ANY other applications that need read or read/write access to the web archiving stacks?
- Do we ever need to update/delete files in the stacks?
- How can we change the contentMetadata generator to use the appropriate stacks volume? What if we need to reorganize partitions later?
- Can we reuse or version the Moab::StorageRepository class in the moab-versioning gem?
- Why don't we use `/stacks` for all the WARCs?

## (B) Distributed file system at system-level

This would implement a clustered distributed file system at the system-level. Depending on the solution, it may change how the API of how applications read/write data. Most distributed files systems implement sharding at the block-level and manage free space at the node-level.

There are a variety of open-source solutions, such as [HDFS (Hadoop)](https://hadoop.apache.org) or [iRODS](https://irods.org/documentation/), and vendor products, like [Amazon S3](https://aws.amazon.com/getting-started/projects/migrate-petabyte-scale-data).

Many HDFS deployments, for example, are petabyte-scale with inexpensive disk and hardware. Node deployments use local disk rather than NFS mounts, typically. HDFS, in particular, provides an NFS gateway for a cluster which makes the HDFS data storage accessible via the Linux filesystem, but it does not support random write workloads.

#### Costs

- This is a non-trivial amount of effort for both systeam and the application developers.
- Applications would need to use the storage API, not the native Linux filesystem, unless we implement an NFS or FUSE gateway.
- For an open source solution, we would manage our own storage clusters and software on an ongoing basis.
- For a vendor solution, we would need to manage that relationship and monetary costs.

#### Open questions

- We could implement a middleware layer for a Storage Web Service that generically solves a repo-based read/write file service.

## (C) Virtual mount at system-level

This would implement a hardware or system-level solution to make very large "virtual" mounts. Vendors have solutions that provide multi-PB volumes, for example, [NetApp has an "infinite volume"](https://library.netapp.com/ecmdocs/ECMP1368017/html/GUID-09E4F8FA-92D1-4746-BCC1-F6EBDB8B9A62.html) offering.

Applications would simply use the filesystem as-is via NFS.

Details forthcoming after discussion with systeam...

#### Costs

- Most likely this would be a vendor solution that would cost money and require systeam to manage.

# Storage for CDX index files

## AGREED: Isolate index files

We will implement a decidated NFS mount partition for the indices (see Issue [#22](https://github.com/sul-dlss/web-archiving/issues/22)), thus we will have a new 1TB NFS mount:

- `/web-archiving-stacks/data/indices`

This will not improve performance significantly, but it will improve the organization and keep the partition distinct (and ignorant) for the shared storage plan in (A). Because the sort/merge operation is heavily sequential scans of the disk, implementing faster SSD disks won't improve performance that much over Hybrid or HDD disks. On the read side, SSD disks would be faster, but speeding up the OpenWayback interface isn't in scope.

#### Costs

- This is systeam work with no changes to the application-level.