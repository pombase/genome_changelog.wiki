## Automatic reference addition to changes

The "Reference" column in the tables present in `results/pombase_tables` can be populated automatically for <u>CHANGES to existing features</u>  where a `db_xref` qualifier is added / removed from a feature in a revision where the feature changes. Examples:
* In revision 8236 these changes are made to `chromosome1.contig`:
    ```diff
    Index: chromosome1.contig
    ===================================================================
    --- chromosome1.contig	(revision 8235)
    +++ chromosome1.contig	(revision 8236)
    @@ -54280,10 +54280,11 @@
    FT                   /db_xref="PMID:29914874"
    FT                   /systematic_id="SPNCRNA.3382"
    FT                   /product="non-coding RNA"
    -FT   ncRNA           complement(3084610..3086022)
    +FT   ncRNA           complement(join(3084610..3084759,3084816..3086022))
    FT                   /db_xref="PMID:29914874"
    FT                   /db_xref="PMID:18157152"
    FT                   /db_xref="PMID:18157149"
    +FT                   /db_xref="PMID:19052544"
    FT                   /synonym="SPNG585"
    FT                   /synonym="SPNCRNA.884"
    FT                   /product="telomerase RNA"
    ```

* This gets recorded in the file `results/pombase_tables/gene-coordinate-change-data.tsv` as:

    ```tsv
    2022-05-24	SPNCRNA.214	ter1	after	I:complement(join(3084610..3084759,3084816..3086022))		PMID:19052544
    2022-05-24	SPNCRNA.214	ter1	before	I:complement(3084610..3086022)			
    ```

## Automatic recording of merges in Comment column

There is no need to manually indicate into which existing gene a deleted gene was merged into, as long as the deleted gene exists as a synonym of the existing gene. For instance, the information from this CDS feature:
    
```
FT   CDS             complement(1905728..1905820)
FT                   /synonym="SPAC110.05"
[...]
FT                   /systematic_id="SPAC110.06"
```

Is used to populate the comment in this line in `results/pombase_tables/removed-gene-data-protein-coding.tsv`:

```tsv
SPAC110.05		2016-07-14	complement(1905728..1905820)	Merged into SPAC110.06	
```


## Manual reference and comment addition to changes, new genes and deleted genes

To manually add comments and references to changes, removal/merges or additions add rows to the files:

```
gene_changes_comments_and_pmids
├── gene-coordinate-change-data.tsv > for changes
├── new-gene-data.tsv > for new genes
└── removed-gene-data.tsv > for removed genes
```

* Changes: The comments will be added to the change applied to the gene with the indicated systematic_id that has the closest date to the one indicated.
    > Legacy columns were removed in [this commit](https://github.com/pombase/genome_changelog/commit/c8633809ef4b939e97f5fc302621d4fc1ead477a)
* New genes: Only one row per gene should exist. The date column is legacy and is not used.
* Removed genes: Only one row per gene should exist. The date column is legacy and is not used. There is no need to indicate into which existing gene a deleted gene was merged into (see above).

After editing the file, run the GitHub action that runs the pipeline and the files in `results/pombase_tables` will be updated.
