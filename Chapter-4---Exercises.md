### Recap - List
```python
your_list.index() # find position
your_list.append() # add one item at the end
your_list.insert() # insert an input item at the position you want
your_list.remove() # remove an input item
your_list.copy() # copy list
your_list.reverse() # reverse the list
your_list.sort() # sort the list
```
### Exercise - List
* Create a list of your five favorite numbers in a random order.
  * Print your list of numbers
  * Print your numbers in a reverse order
  * Print your numbers in increasing order
  * Print your numbers in decreasing order
  * Print your original list

### Recap - For loop
```python
# for loop syntax
for i in a_list:
    do something

# looping with ranges
for n in range(6):
    print(n)

# reading files with for loop
file = open("some_file.txt")
for line in file:
    print(line)
file.close()

# or using with open() as
with open("some_file.txt") as file:
    for line in file:
        print(line)
```

### Exercise - For loop
* Trimming sequences.
  * Read the [input.txt](https://raw.githubusercontent.com/statonlab/IntroToPython/master/input.txt) file in. - hint: use a for loop to read the file line by line. 
```python
for line in input_file:
    print(line)
# you will see new line at the end of every sequence, to remove the new line, do:
    seq = line.rstrip('\n')
```
  * Trim the first 14 bases - hint: we want to keep the 15th base till end. Use `[14:]` to subset the sequences.
  * Print the length of trimmed sequences on screen - hint: `len()` function will count the length.
  * Write the trimmed sequences into a file `trimmed.txt`. Expected output content:
```
TCGATCGATCGATCGATCGATCGATCGATCGATCGATCGATC
ACTGATCGATCGATCGATCGATCGATGCTATCGTCGT
ATCGATCACGATCTATCGTACGTATGCATATCGATATCGATCGTAGTC
ACTATCGATGATCTAGCTACGATCGTAGCTGTA
ACTAGCTAGTCTCGATGCATGATCAGCTTAGCTGATGATGCTATGCA
```


* Extract exons from a genomic sequence.      
Download the two files: [genomic_dna2.txt](https://raw.githubusercontent.com/statonlab/IntroToPython/master/genomic_dna2.txt) and [exons.txt](https://raw.githubusercontent.com/statonlab/IntroToPython/master/exons.txt)
  * Read the `genomic_dna2.txt` as one string and read the `exons.txt` file line by line. 
  * Turn the numbers into integer
  * Extract the matching part of the genomic DNA
  * Concatenate all exon sequences together
  * Calculate the percentage of coding region and print on screen            
  * **Bonus**: Write the exon sequences into a fasta file `exons.fasta`, expected content:
```text
>exon1
TCGTACCGTCGACGATGCTACGATCGTCGATCGTAGTCGATCATCGATCGATCG
>exon2
TCGATCGATCGATATCGATCGATATCATCGATGCATCGATCATCGATCGATCGATCGATCGA
>exon3
TCGATCGATCGATCGTAGCTAGCTAGCTAGATCGATCATCATCGTAGCTAGCTCGACTAGCTACGTACGATCGATGCATCGATCGTA
>exon4
ACGATCGATCGATCGATCGATCGATCGATCGATCGATCGATCGTAGCTAGCTACGATCG
```
Hints: you can start your code as:
```python
# create two lists to store exons start positions and end positions:
start = []
end = []
# open the two input files and one output file at the same time
with open("genomic_dna2.txt","r") as genome, open("exons.txt","r") as positions, open("exons.fasta","w") as output:
    genome_seq = genome.read().rstrip('\n') # read the genomic_dna as one string and strip the new line
    for line in positions:
        exon_position = line.strip('\n').split(',') # read exons.txt line by line and split each line into two numbers
        start.append(int(line[0])) # add the start positions into start list one by one.
        end.append(int(line[1])) # add the end positions into end list one by one.
# Now you have the genomic sequence, exon start and end positions, write your own code to extract the exons and calculate the length of each exon and print the length on screen:


```




