I installed biopython on my mac through this command:

```
pip3 install biopython
```

You may wish to try anaconda instead.

See if the install worked. Create this simple script and run it on the command line as normal. If it doesn't complain, you should have BioPython installed
```
import Bio
```

Example script 1 - Lets create a sequence object and do some common sequence manipulations.
```
from Bio.Seq import Seq
my_seq = Seq("AGTACACTGGT")
print(my_seq)
print(my_seq.complement())
print(my_seq.reverse_complement())
print(my_seq.complement())
```


Example script 2 - We'll parse through the sequences in a fasta file and print their lengths. Get [the fasta file first](https://raw.githubusercontent.com/biopython/biopython/master/Doc/examples/ls_orchid.fasta)

```
from Bio import SeqIO

for seq_record in SeqIO.parse("ls_orchid.fasta", "fasta"):
    print(seq_record.id)
    print(len(seq_record))

```

[Visit the Biopython Tutorial and Cookbook](http://biopython.org/DIST/docs/tutorial/Tutorial.html), which has amazing documentation and an incredible number of useful examples.
