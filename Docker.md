## Running antigen.garnish with Docker

```sh
docker pull leeprichman/antigen_garnish

cID=$(docker run -it -d leeprichman/antigen_garnish /bin/bash)
```

### Install netMHC binaries (academic license)

```sh
# copy netMHC tars to container; change version names as appropriate

netMHC="netMHC-VERSION.Linux.tar.gz"
netMHCII="netMHCII-VERSION.Linux.tar.gz"
netMHCpan="netMHCIIpan-VERSION.Linux.tar.gz"
netMHCIIpan="netMHCpan-VERSION.Linux.tar.gz"

docker cp $netMHC $cID:/$netMHC
docker cp $netMHCII $cID:/$netMHCII
docker cp $netMHCpan $cID:/$netMHCpan
docker cp $netMHCIIpan $cID:/$netMHCIIpan

docker exec $cID config_netMHC.sh
```

### Interactive use

```sh
docker exec -it $cID bash
```

### VCF input

```sh
# For tumor allelic fraction to be recognized, input vcf file name must match the vcf tumor sample name
# For many vcfs, the tumor sample name is "TUMOR"; therefore, input vcf file names in the following format would all work:
# TUMOR.vcf, TUMOR_se.vcf, TUMOR.ann.vcf, and TUMOR.vcf.gz
#
# MHC input is a JSON file from xHLA or a 2-column tab or comma-separated file ending in "mhc.txt"
# Example:
#       sample_id,MHC
#       mysample.vcf,H-2-Kb H-2-Db H-2-IAb
#   Or:
#       sample_id,MHC
#       mysample.vcf,HLA-A*02:01 HLA-B*07:02 or H-2-Kb H-2-Db
# The MHC alleles must be a space-separated string as shown here
#
#
# Optional: RNA transcript level count matrix to be matched against (minimum tpm = 1), named "*counts*"
# must contain a first column of Ensembl Transcript IDs, and a column named "tpm".

VCFO="TUMOR.vcf"
MHC="hla.json"

docker cp $VCFO $cID:/$VCFO
docker cp $MHC $cID:/$MHC

# run antigen.garnish
docker exec $cID run_antigen.garnish.R
```

### Peptide or transcript input

Start and configure the container as described above.

```sh

```
# One or more tab or comma-separated input files 
# with the pattern "docker_input" in the file name are required

# Example transcript input
#
#     Column name                 Example input
#
#     sample_id                   sample_1
#     ensembl_transcript_id       ENST00000311936
#     cDNA_change                 c.718T>A
#     MHC                         HLA-A*02:01 HLA-A*03:01
#

# Example peptide input
#
#     Column name                 Example input
#
#     sample_id                   sample_1
#     pep_mut                     MTEYKLVVVDAGGVGKSALTIQLIQNHFV
#     mutant_index                25
#     MHC                         HLA-A*02:01 HLA-A*03:01


INPUT="docker_input.csv"

docker cp $INPUT $cID:/$DT

# run antigen.garnish
docker exec $cID run_antigen.garnish_direct.R
```
