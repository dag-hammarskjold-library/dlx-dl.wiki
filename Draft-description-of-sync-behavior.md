The `dlx-dl-sync` script compares records between central DB and DL. Any records, within a given search criteria, that are different in DL from central DB get updated in DL. Any records that are not found in DL (new records) are exported as a whole.

At this time, the script runs automatically every ten minutes for bibs and auths each. Out of an abundance of caution, it checks all records modified in the previous 24 hours. Records count as modified if any metadata or files linked to the record have been updated.

The script checks if the last update has been indexed in DL yet by searching for the updated DL record's 005 field (the DL 005 field gets updated with a timestamp when the record is updated in DL, but the record is not searchable until the DL search indexes have processed the updates).

[There is a dashboard hosted by AWS to monitor the exports.](https://cloudwatch.amazonaws.com/dashboard.html?dashboard=Lambda-UNDL&context=eyJSIjoidXMtZWFzdC0xIiwiRCI6ImN3LWRiLTk1MDIzNjUzNzk0OSIsIlUiOiJ1cy1lYXN0LTFfb256a1pUMmphIiwiQyI6IjZycXFqbm1mZzc2c3RyZzc3ZTZiZW1pbmZzIiwiSSI6InVzLWVhc3QtMTozNGVhYTA4ZS1lMjRkLTRlOGYtYmNjZS03NDI2YmI2Y2U4NzEiLCJPIjoiYXJuOmF3czppYW06Ojk1MDIzNjUzNzk0OTpyb2xlL3NlcnZpY2Utcm9sZS9DbG91ZFdhdGNoRGFzaGJvYXJkLVB1YmxpYy1SZWFkT25seVdpdGhMb2dzLUxhbWJkYS1VTkRMLUQ5WFdVVVFDIiwiTSI6IlB1YmxpYyJ9) AWS Lambda is the cloud environment where the sync is run. 


#### Fields skipped/not compared
* 035, 909, 949, 998

#### Fields that are manipulated before submission to DL
* 001
    * 001 is deleted
* 035
    * Any existing 035$a is moved to 035$x
    * 035$a is set to the central DB record ID (bib# or auth#). For bib records the value is prepended with "(DHL)", while auth records get "(DHLAUTH)"
* 856
    * If the URL in central DB's 856$u is from certain domains ("digitization.s3.amazonaws.com", "undl-js.s3.amazonaws.com", "un-maps.s3.amazonaws.com", "dag.un.org"), the files are imported into DL through its file import mechanism.
    * If there are files found in central DB's file system that go with the record, the files are imported into DL through its file import mechanism.
* 980
    * 980$a is set to "BIB" or "AUTH"
    * For auth records: add an additional 980 field with $a set to type of auth record ("PERSONAL", "CORPORATE", etc.)
* All auth-controlled fields
    * The value of the "xref" field in central DB is placed in subfield $0 and prepended with "(DHLAUTH)"

#### Records skipped by the sync/export
* Any record where 245$a starts with "Work in progress" (case insensitive)




