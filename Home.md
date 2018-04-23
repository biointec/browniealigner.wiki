# Getting Started
Welcome to the brownieAligner wiki page!

brownieAligner is part of brownie software (see wiki page: https://github.com/jfostier/brownie/wiki).

brownieAligner aligns short Illumina reads to the de Bruijn graphs. To do this you need first builds the graph based on an input data (could be a reference genome for example) 

brownie index [options] file1 [file2]...;

Then align your reads to the graph. 

brownie align [options] [file_options] file1 [[file_options] file2]...

options:

        cout << "  -h\t--help\t\tdisplay help page\n";
        cout << " [options arg]\n";
        cout << "  -k\t--kmersize\tkmer size [default = 31]\n";
        cout << "  -t\t--threads\tnumber of threads [default = available cores]\n";
        cout << "  -e\t--essa\t\tsparseness factor of index structure [default = 1]\n";
        cout << "  -nBB\t--noBranchAndBound\t do not use branch&Bound pruning\n" ;  
        cout << "  -nMM\t--noMarkovModel\t do not use Markov Model\n" ; 
