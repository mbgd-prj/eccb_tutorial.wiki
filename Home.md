# Tutorial for MBGD

## Preparation

1. Download data from Microbiome Datahub

       wget https://mdatahub.org/api/dl/sequence/cds/GCA_003536665.1
       wget https://mdatahub.org/api/dl/sequence/cds/GCA_011524435.1
       wget https://mdatahub.org/api/dl/sequence/cds/GCA_013393615.1

2. Convert data format for DomClust

       gzip -dc GCA_003536665.1 | sed 's/^>MGA_[0-9]*|/Balt:/' > B_altitudinis.faa
       gzip -dc GCA_011524435.1 | sed 's/^>MGA_[0-9]*|/Bcab:/' > B_cabrialesii.faa
       gzip -dc GCA_013393615.1 | sed 's/^>MGA_[0-9]*|/Bson:/' > B_sonorensis.faa

## Input data on MyMBGD mode

1. Access to MBGD (https://mbgd.nibb.ac.jp) and click MyMBGD Mode to enter MyMBGD mode.

1. Login as a guest user and click Enter/Edit Input Data.

1. 