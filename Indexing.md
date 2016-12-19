See the [developer documentation in Consul](https://consul.stanford.edu/display/WARC/Web+Archiving+Development+Documentation) for the details on our workflows.

On 12/15, we agreed on option (C).

## (A) Proposal to make CDX merge step asynchronous

Currently, for every item (druid) we have to merge the CDX files from the item's WARC files into a single master CDX index file. This master index file is very large (>100GB) and the step take a significant amount of time.

The proposal is to implement the merge as an asynchronous process so the current `cdx-merge-sort-publish` step simply leaves the needed CDX files for the item in the `cdx_working/` folder and indicates to the asynchoronous process that those CDX files need merging. Then a cron job will perform the merge on a daily basis.

The implications on SWAP (OpenWayback) is that new items will only be visible in daily batches.

#### Open questions

- ???

## (B) Proposal to split CDX files by collection

OpenWayback has a [`WatchedCDXSource` facility](https://github.com/iipc/openwayback/wiki/WatchedCDXSource:-Dynamically-Adding-CDX-Indexes) for dynamically monitoring a folder for multiple CDX files. Rather than one big CDX file, we will implement several smaller CDX files partitioned by collection druid.

There are currently 26 collections and we don't anticipate it growing more than a few hundred. Here are all the accessioned collections as of 12/12/16:

```
bp350ns9783 cr827qv5481 ct981gp6651 dd229dt6421 fj976ng3949 jr020vk9176
jr718nx9401 jt898xc8096 kb263cw9779 kh149kf8484 kz219qj4741 mk656nf8485
mm553tf6423 nd454jc5512 ny668qj7064 pr667nx7047 qc398by6897 qf441zz1840
rt529ft9258 tf197ww0897 tr960gh0976 wk956yb8565 wx013sp9826 xq062nv6119
xs048zp7815 zh439hc0988
```

#### Configuration

```xml
<property name="source">
    <bean class="org.archive.wayback.resourceindex.WatchedCDXSource">
        <property name="recursive" value="false" />
        <property name="filters">
            <list>
                <value>^.+\.cdx$</value>
            </list>
        </property>
        <property name="path" value="${wayback.basedir}/indices/cdx" />
    </bean>
</property>
```

#### Open questions

- How much slower will SWAP be having to search through O(10) CDX files?
- How much do we expect the number of collections to grow?
- Is the data distribution sufficiently normal? Or will we just have a few really big files and the rest small?

## AGREED: (C) Proposal to split CDX files by "log"-date

This is an [idea from the openwayback-dev mailing list](https://groups.google.com/forum/#!topic/openwayback-dev/u0Iu21AdnIc). Rather than collections as in (C), we'd partition by date, e.g.,:

- Layer 0 - today's index
- Layer 1 - this month's index
- Layer 2 - this year's index
- Layer 3 - the rest of the index

This has the benefit of making all search queries use no more than 4 CDX files. This will require, however, more sophisticated management of the index files. That can be mitigated by using an existing database tool with log-structured merge-tree support (e.g., RocksDB) -- basically, something that can roll up the data from 0 -> 1 -> 2 -> 3.

#### Configuration

```xml
<bean class="org.archive.wayback.resourceindex.CompositeSearchResultSource">
  <property name="CDXSources">
    <list>
      <value>${wayback.basedir}/indices/cdx/index-level0.cdx</value>
      <value>${wayback.basedir}/indices/cdx/index-level1.cdx</value>
      <value>${wayback.basedir}/indices/cdx/index-level2.cdx</value>
      <value>${wayback.basedir}/indices/cdx/index-level3.cdx</value>
    </list>
  </property>
</bean>
```

#### Open questions

- How would we implement the data rollup? We could do this via cron and use a time-based approach (needs more specifics).
- How do we need to change the robot step to see the new level 0 file?

#### Costs

This option requires development time as tracked in Issue [#47](https://github.com/sul-dlss/was_robot_suite/issues/47) and Issue [#25](https://github.com/sul-dlss/openwayback/issues/25).