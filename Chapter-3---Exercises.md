## Splitting genomic DNA

We'll use a file called genomic_dna.txt – it contains the same piece of genomic DNA that we were using in the final exercise from the previous chapter. Write a program that will split the genomic DNA into coding and non-coding parts, and write these sequences to two separate files. We'll start with our code from yesterday.

Input file: [genomic_dna.txt](https://github.com/statonlab/IntroToPython/raw/master/genomic_dna.txt) 

Starting code: [introns3.py](https://github.com/statonlab/IntroToPython/raw/master/introns3.py)
  
## Make a fasta file
Write a program that will create a FASTA file from three sequences – make sure that all sequences are in uppercase and only contain the bases A, T, G and C.

Here is some code to get you started:
```
# set the values of all the header variables
header_1 = "ABC123"
header_2 = "DEF456"
header_3 = "HIJ789"

# set the values of all the sequence variables
seq_1 = "ATCGTACGATCGATCGATCGCTAGACGTATCG"
seq_2 = "actgatcgacgatcgatcgatcacgact"
seq_3 = "ACTGAC-ACTGT--ACTGTA----CATGTG"

##------ YOUR CODE HERE -----------

with open("my_fasta_file.fasta", "w") as fasta_fh:
	fasta_fh.write(">" + header_1 + "\n")
	fasta_fh.write(seq_1 + "\n")
	fasta_fh.write(">" + header_2 + "\n")
	fasta_fh.write(seq_2 + "\n")	
	fasta_fh.write(">" + header_3 + "\n")
	fasta_fh.write(seq_3 + "\n")


##---------------------------------

# ok output

# >ABC123
# ATCGTACGATCGATCGATCGCTAGACGTATCG
# >DEF456
# actgatcgacgatcgatcgatcacgact
# >HIJ789
# ACTGAC-ACTGT--ACTGTA----CATGTG

# optimal output

# >ABC123
# ATCGTACGATCGATCGATCGCTAGACGTATCG
# >DEF456
# ACTGATCGACGATCGATCGATCACGACT
# >HIJ789
# ACTGACACTGTACTGTACATGTG
```