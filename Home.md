# BASTA - BAsic Sequence Taxonomy Annotation

BASTA was developed to enable a basic taxonomy annotation based on a **L**ast **C**ommon **A**ncestor algorithm similar to the one implemented in MEGAN. BASTA allows annotation of any kind of sequence or group of sequences, e.g., contigs, protein and gene sequences, reads, contig bins etc based on the NCBI taxonomy and sequence comparison tools such as blast and diamond.



## Why LevelDB ?
Currently, BASTA uses levelDB (https://github.com/google/leveldb) for storage of NCBI taxonomies and mapping files. The reason is that the otherwise preferred database system SQLite can lead to locking errors when used on infrastructure that mounts hard drives using Network File System (NFS) which is often the case on compute clusters.



# INSTALLATION

BASTA depends on LevelDB and the python wrapper Plyvel as well as a few non-standard python libraries which can easily installed using pip.

## Required Python Libraries (non levelDB)
* gzip
* hashlib


## LevelDB installation: MacOSX
The easiest way to install BASTA on MacOSX is through homebrew (https://brew.sh/) and pip.

`brew install leveldb
pip install Plyvel`

**NOTE**
Often MacOSX can't find the leveldb header files. If so try:

`pip install --global-option=build_ext --global-option="-I/usr/local/include" --global-option="-L/usr/local/lib" Plyvel`


## LevelDB installation: Ubuntu

LevelDB can be installed using aptitude:

`sudo apt-get update
sudo apt-get install python-leveldb
pip install Plyvel`
