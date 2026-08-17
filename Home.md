# Tutorial for MBGD

## Preparation

data[file](http://github.com/mbgd-prj/eccb_tutorial/tree/main/data/bson.gbk)

1. Download data from Microbiome Datahub

       wget https://mdatahub.org/api/dl/sequence/protein/GCA_003536665.1
       wget https://mdatahub.org/api/dl/sequence/protein/GCA_011524435.1
       wget https://mdatahub.org/api/dl/sequence/protein/GCA_013393615.1

2. Convert data format for DomClust

       gzip -dc GCA_003536665.1 | sed 's/^>MGA_[0-9]*|/>u_bal:/' > B_altitudinis.faa
       gzip -dc GCA_011524435.1 | sed 's/^>MGA_[0-9]*|/>u_bca:/' > B_cabrialesii.faa
       gzip -dc GCA_013393615.1 | sed 's/^>MGA_[0-9]*|/>u_bso:/' > B_sonorensis.faa

## Input data on MyMBGD mode

1. Access to MBGD (https://mbgd.nibb.ac.jp) and click MyMBGD Mode to enter MyMBGD mode.

1. Login as a guest user and click Enter/Edit Input Data.

1. 