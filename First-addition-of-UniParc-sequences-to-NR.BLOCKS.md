# Initial addition of UniParc sequences
*20 Aug 2015 @ PNNL*


1. working on accum1, downloaded unparc_active.fasta

          wget 'ftp://ftp.uniprot.org/pub/databases/uniprot/current_release/uniparc/uniparc_active.fasta.gz'

          fasta2flex -F uniparc_active.fasta >uniparc_active.flex.fasta 

    (initially that was done in blocks, re-creating 30sep2015 to verify)

    Script fasta2flex found [here](https://github.com/proteinuniverse/docs/blob/master/Scripts/fasta2flex)

*9 sep 2015 to present @ BNL*

2. working on celero, transferred uniparc_active.flex.fasta from accum1

3. 'numseqs uniparc_active.flex.fasta'
    91649762

4. compile uniq ids from NR.BLOCKS

        grep "^>" NR.BLOCKS/{bp,kpm,nr36}.*.flex.md5.fa | sed -e 's/^.*>//' > mcc.full.blocks.list

        sort mcc.full.blocks.list >mcc.full.blocks.list.sorted.uniq

        uniq -d mcc.full.blocks.list.sorted.uniq   # no duplicates

5. subtract sequences with these IDs from uniparc

       ./extract_sequences_list -uv mcc.full.blocks.list.sorted.uniq < uniparc_active.flex.fasta > nrunipa
rc.all.flex.md5.fa

  result:

        nruniparc.all.flex.md5.fa  - uniparc sequences not already in NR.blocks

        numseqs nruniparc.all.flex.md5.fa 
        84196742