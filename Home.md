# BASTA - BAsic Sequence Taxonomy Annotation

BASTA was developed to enable a basic taxonomy annotation based on a **L**ast **C**ommon **A**ncestor algorithm similar to the one implemented in MEGAN. BASTA allows annotation of any kind of sequence or group of sequences, e.g., contigs, protein and gene sequences, reads, contig bins etc based on the NCBI taxonomy and tabular sequence comparison output.


## How does it work ?
Given a sequence comparison file, e.g. a tabular blast output file of query sequences against a database of sequences that have a NCBI accession number, BASTA takes the best X hits (default = 4) of each sequence and determines the Last Common Ancestor of these. The definition of _best hit_ can be adjusted using e-value, alignment length and percent identity of each hit. 

## Accession vs GI numbers
BASTA uses NCBI accession numbers to determine taxon_ids of hit sequences based on mapping files provided by the NCBI and not gi numbers. Thus the announcement that the NCBI will discontinue GI numbers does not affect BASTA.

## Supported sequence comparison files
Per default BASTA expects tabular sequence comparison files in blast output, i.e., blast _outfmt_ option set to 6. However, BASTA can be easily customised to use any tabular output as long as a line contains values for the query and subject sequence name, e-value, alignment length and percent identity.

## Supported databases
As long as the hit or matching sequences' names include an NCBI accession number BASTA will be able to annotate these. BASTA provides functions to download and process mapping files for accession-to-taxonid for all NCBI databases such as protein sequences (e.g. Uniprot accession numbers), nucleotide sequences (e.g. Genbank accession numbers), NCBI's whole genome sequence accession numbers, Protein Database (PDB) accession numbers and others. 


