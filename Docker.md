### Running antigen.garnish via Docker

```sh
docker pull leeprichman/antigen_garnish

cID=$(docker run -it -d leeprichman/antigen_garnish /bin/bash)
```

#### Install netMHC binaries (academic license)

Copy netMHC tars to container, changing version names as appropriate:

```sh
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

#### Interactive use

```sh
docker exec -it $cID bash
```

#### VCF input

Input VCF file name must match the VCF tumor sample name for tumor allelic fraction to be recognized. For many VCFs, the tumor sample name is "TUMOR". In this case, the following input VCF file names would all work:

```
TUMOR.vcf
TUMOR_se.vcf
TUMOR.ann.vcf
TUMOR.vcf.gz
```

MHC input is a JSON file from xHLA or a 2-column tab or comma-separated file ending in "mhc.txt" with the following format:

```
Mouse:
       sample_id,MHC
       mysample.vcf,H-2-Kb H-2-Db H-2-IAb
Human:
       sample_id,MHC
       mysample.vcf,HLA-A*02:01 HLA-B*07:02 or H-2-Kb H-2-Db
```

```sh
VCFO="TUMOR.vcf"
MHC="hla.json"

docker cp $VCFO $cID:/$VCFO
docker cp $MHC $cID:/$MHC

# run antigen.garnish
docker exec $cID run_antigen.garnish.R
```

#### Peptide or transcript input

Start and configure the container as described above. One or more tab or comma-separated input files with the pattern "docker_input" in the file name with the following format are required:

```
Example transcript input

     Column name                 Example input

     sample_id                   sample_1
     ensembl_transcript_id       ENST00000311936
     cDNA_change                 c.718T>A
     MHC                         HLA-A*02:01 HLA-A*03:01


 Example peptide input

     Column name                 Example input

     sample_id                   sample_1
     pep_mut                     MTEYKLVVVDAGGVGKSALTIQLIQNHFV
     mutant_index                25
     MHC                         HLA-A*02:01 HLA-A*03:01
```

```sh
INPUT="docker_input.csv"

docker cp $INPUT $cID:/$DT

# run antigen.garnish
docker exec $cID run_antigen.garnish_direct.R
```