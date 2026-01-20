# AUGUSTUS_to_detail

Counting Protein-Coding Genes from Your GFF

Method 1: Count genes with CDS (most reliable)
bash# Count unique genes that have CDS features
awk '$3=="CDS"' your_annotation.gff3 | grep -oP 'gene_id=\K[^;]+' | sort -u | wc -l

# Or simpler (count genes with at least one CDS):
grep "CDS" your_annotation.gff3 | cut -f9 | grep -oP 'gene_id=\K[^;]+' | sort -u | wc -l
Method 2: Using AGAT (it understands this format)
bashagat_sp_statistics.pl --gff your_annotation.gff3 -o stats.txt
AGAT will automatically recognize genes with CDS as protein-coding and give you counts.
Method 3: Simple gene count
bash# Total number of genes
grep -c $'\tgene\t' your_annotation.gff3

# Or
awk '$3=="gene"' your_annotation.gff3 | wc -l
Since your AUGUSTUS output only has gene, transcript, exon, CDS, intron, start_codon, and stop_codon features, all of your genes are protein-coding genes (they all have CDS features).
For Non-Coding RNAs
You'll need to run separate annotation tools:
tRNAs:
bashconda install -c bioconda trnascan-se
tRNAscan-SE -o tRNA.out -f tRNA.ss --thread 4 genome.fasta
# Count tRNAs:
grep -v "^#" tRNA.out | wc -l
rRNAs:
bashconda install -c bioconda barrnap
barrnap --kingdom euk --threads 4 genome.fasta > rRNA.gff
# Count rRNAs:
grep -c "rRNA" rRNA.gff
miRNAs (optional, more complex):
bash# Option 1: Infernal with Rfam
conda install -c bioconda infernal

# Option 2: miRDeep2 (if you have small RNA-seq data)
Quick Summary for Your Genome
For your specific file, here's what I'd run:
bash# 1. Count protein-coding genes
echo "Protein-coding genes:"
awk '$3=="gene"' your_annotation.gff3 | wc -l

# 2. Count transcripts
echo "Transcripts:"
awk '$3=="transcript"' your_annotation.gff3 | wc -l

# 3. Annotate tRNAs
tRNAscan-SE -o tRNA.out genome.fasta
echo "tRNAs:"
grep -v "^#" tRNA.out | tail -n +4 | wc -l

# 4. Annotate rRNAs
barrnap --kingdom euk genome.fasta > rRNA.gff
echo "rRNAs:"
grep -c "rRNA" rRNA.gff

# 5. Get comprehensive stats with AGAT
agat_sp_statistics.pl --gff your_annotation.gff3 -o genome_statistics.txt
