### Quick start example

1. Demultiplex R1 and R2 FASTQs based on sample index contained in I1, I2:

        python demultiplex.py --read1 Undetermined_S0_L001_R1_001.fastq.gz --read2 Undetermined_S0_L001_R2_001.fastq.gz --index1 Undetermined_S0_L001_I1_001.fastq.gz --index2 Undetermined_S0_L001_I2_001.fastq.gz

2. Add molecular index to R1 and R2 read headers:

        SAMPLEID="TAGGCATGTGGATTAT"
        python umitag.py --read1_in $SAMPLEID.R1.fastq --read2_in $SAMPLEID.R2.fastq --read1_out $SAMPLEID.umi.R1.fastq --read2_out $SAMPLEID.umi.R2.fastq --index1 $SAMPLEID.I1.fastq --index2 $SAMPLEID.I2.fastq

3. Consolidate reads with the same molecular index:

        python consolidate.py $SAMPLEID.umi.R1.fastq $SAMPLEID.consolidated.R1.fastq 15 0.9
        python consolidate.py $SAMPLEID.umi.R2.fastq $SAMPLEID.consolidated.R2.fastq 15 0.9

