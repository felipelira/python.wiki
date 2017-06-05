### Data processing after generating a complete database using Mothur "create.database" script.
### Separate the taxonomy data associated with the Otus information.

#########################################################################################
#!/usr/bin/env python
# extract taxonomy information associated with the Otus name from mothur.database file
import re
import sys
import operator

file = open(sys.argv[1], 'r')
dict = {}
for line in file:
	otu = line.strip().split('\t')[0]
	taxonomy = line.strip().split('\t')[-1]
	tax_fix = re.sub(r'\(\d+\)','', taxonomy)
	dict[otu] = tax_fix
for k, v in dict.iteritems():
	print k +'\t'+ v
##########################################################################################