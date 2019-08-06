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
  * Read the [input.txt](https://raw.githubusercontent.com/statonlab/IntroToPython/master/input.txt) file in.
  * Trim the first 14 bases
  * Print the length of trimmed sequences on screen
  * Write the trimmed sequences into a file `trimmed.txt`

* Extract exons from a genomic sequence.      
Download the two files: [genomic_dna2.txt](https://raw.githubusercontent.com/statonlab/IntroToPython/master/genomic_dna2.txt) and [exons.txt](https://raw.githubusercontent.com/statonlab/IntroToPython/master/exons.txt)
  * Read the `genomic_dna2.txt` as one string and read the `exons.txt` file line by line
  * Split each exon line into two numbers
  * Turn the numbers into integer
  * Extract the matching part of the genomic DNA
  * Concatenate all exon sequences together
  * Calculate the percentage of coding region and print on screen
  * Write the exon sequences into a fasta file `exons.fasta` like this:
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





