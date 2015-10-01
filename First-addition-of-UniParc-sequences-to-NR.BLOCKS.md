# Initial addition of UniParc sequences
*this is documenting a one-time thing for the record; the pipeline will be the way to go in the future*


***

*20 Aug 2015 @ PNNL*


1. working on accum1, /mnt/users/mccorkle/UniParc, downloaded unparc_active.fasta

          wget 'ftp://ftp.uniprot.org/pub/databases/uniprot/current_release/uniparc/uniparc_active.fasta.gz'

          fasta2flex -F uniparc_active.fasta >uniparc_active.flex.fasta 

    (initially that was done in blocks, am re-creating 30sep2015 to verify)

    (Script `fasta2flex` found [here](https://github.com/proteinuniverse/docs/blob/master/Scripts/fasta2flex))

*At this point on, all fasta files are flex md5 header-ed.*

***

*9 sep 2015 to present @ BNL*

2. working on celero, /bigdata/PUP, transferred uniparc_active.flex.fasta from accum1

3. count UniParc sequences: `numseqs uniparc_active.flex.fasta`
    = 91649762

   (Script `numseqs` found [here](https://github.com/proteinuniverse/docs/blob/master/Scripts/numseqs).)

4. compile uniq ids from NR.BLOCKS

        grep "^>" NR.BLOCKS/{bp,kpm,nr36}.*.flex.md5.fa | sed -e 's/^.*>//' > mcc.full.blocks.list

        sort mcc.full.blocks.list >mcc.full.blocks.list.sorted.uniq

        uniq -d mcc.full.blocks.list.sorted.uniq   #  verify that there are no duplicates

5. subtract sequences with these IDs from uniparc

        ./extract_sequences_list -uv mcc.full.blocks.list.sorted.uniq < uniparc_active.flex.fasta > nruniparc.all.flex.md5.fa

  (Script `extract_sequences_list` found [here](https://github.com/proteinuniverse/pipeline/blob/master/scripts/extract_sequences_list.pl))

  result

      nruniparc.all.flex.md5.fa:  uniparc sequences not already in NR.blocks

        numseqs nruniparc.all.flex.md5.fa 
        84196742

5.  chunking up the file in smaller files

        mkdir UniParcPrep    # make preparation and checking area
        cd UniParcPrep

        ../sequence_chunker nruni. .flex.md5.fa  < ../nruniparc.all.flex.md5.fa

    this created 842 files `nruni.aaa.flex.md5.fa` through `nruni.bgj.flex.md5.fa1 of 100,000 sequences each (except the last)

    (Script `sequence_chunker` found [here](https://github.com/proteinuniverse/docs/blob/master/Scripts/sequence_chunker))


6. checking all sequences are in the chunks

         grep "^>" *.flex.md5.fa | sed -e 's/^.*>//' >new_names   # IDs from all chunk files
         cd ..
         grep "^>" nruniparc.all.flex.md5.fa | sed -e 's/^.*>//'  # ID list of initial file
         diff nruni.names  UniParcPrep/new_names                  # no diffs.   good!

7.  transfer to staging directory

         mv nruni.*.flex.md5.fa ../NR.BLOCKS

8.  Lastly, check staging area for totals and duplicates with the new files

    Get new ID list with the UniParcs added

         grep "^>" NR.BLOCKS/*.flex.md5.fa | sed -e 's/^.*>//' >mcc.new.full.blocks.list

    Check counts

         wc -l mcc.full.blocks.list nruni.names 
          9177182 mcc.full.blocks.list
         84196742 nruni.names
         93373924 total

         wc -l mcc.new.full.blocks.list
         93373924 mcc.new.full.blocks.list

    okay, total checks out, now look for dups

         sort mcc.new.full.blocks.list > mcc.new.full.blocks.list.sorted
         uniq -d mcc.new.full.blocks.list.sorted

    no duplicates, good!
