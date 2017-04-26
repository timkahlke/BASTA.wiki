# BASTA - BAsic Sequence Taxonomy Annotation

BASTA was developed to enable a basic taxonomy annotation based on a **L**ast **C**ommon **A**ncestor algorithm similar to the one implemented in MEGAN. BASTA allows annotation of any kind of sequence or group of sequences, e.g., contigs, protein and gene sequences, reads, contig bins etc based on the NCBI taxonomy and sequence comparison tools such as blast and diamond.



## Why LevelDB ?
Currently, BASTA uses levelDB (https://github.com/google/leveldb) for storage of NCBI taxonomies and mapping files. The reason is that the otherwise preferred database system SQLite can lead to locking errors when used on infrastructure that mounts hard drives using Network File System (NFS) which is often the case on compute clusters.
