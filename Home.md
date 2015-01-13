### Quick start example

1. Demultiplex R1 and R2 FASTQs based on sample index contained in I1, I2:

        python demultiplex.py --read1 Undetermined_S0_L001_R1_001.fastq.gz --read2 Undetermined_S0_L001_R2_001.fastq.gz --index1 Undetermined_S0_L001_I1_001.fastq.gz --index2 Undetermined_S0_L001_I2_001.fastq.gz

2. Add molecular index to R1 and R2 read headers:

        python umitag.py --read1_in TAGGCATGTGGATTAT.R1.fastq --read2_in TAGGCATGTGGATTAT.R2.fastq --read1_out TAGGCATGTGGATTAT.umi.R1.fastq --read2_out TAGGCATGTGGATTAT.umi.R2.fastq --index1 TAGGCATGTGGATTAT.I1.fastq --index2 TAGGCATGTGGATTAT.I2.fastq