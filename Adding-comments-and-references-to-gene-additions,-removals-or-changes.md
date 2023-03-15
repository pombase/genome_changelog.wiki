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

## Manual reference and comment addition to changes, new genes and deleted genes
