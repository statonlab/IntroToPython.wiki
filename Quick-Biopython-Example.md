I installed biopython on my mac through this command:

```
pip3 install biopython
```

You may wish to try anaconda instead.

Example script 1
```
from Bio.Seq import Seq
my_seq = Seq("AGTACACTGGT")
print(my_seq)
print(my_seq.complement())
print(my_seq.reverse_complement())
```


Example script 2