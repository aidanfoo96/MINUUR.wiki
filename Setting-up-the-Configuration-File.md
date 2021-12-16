### Accessing the Configuration File
Once the pipeline has been cloned into your working directory, and navigated to the working directory, open the configuration file to set the parameters for the pipeline. The configuration file is located in `../config/config.yaml`. 

### Config Parameters Explained
Here, each config parameter will be explained 

##### QC + Processing
samples: 
The sample list should be stored in the `config` directory as a tab delimited file (TSV). Within the config file, provide a path to the samples list directory. 

kraken_db_location:
Provide MINUUR the path to where your Kraken2 database is located. If you used the install_db.sh script, the Kraken database will be located in the resources directory

input_type: 
Please specify what input type your data is using True or False. Note, only one of `fastq` or `bam` can be true

QC: 
Only applicable if your input was fastq.gz format. `Activate: True` will perform QC with FastQC and trimming with CutAdapt. `CutadaptParams` specifies the trimming parameters to be used on the data. The default given in the config file is `"--minimum-length 50 -q 30"` which will remove sequences <50bp and lower than phred score quality than 30. 

RemoveHostFromFastqGz: 
Only applicable if input was fastq.gz format. This step will remove host DNA from read sequences and convert to a coordinate sorted bam file. Number of threads are specified with `threads`. Path to the indexed host genome directory should be given under `ContaminantIndex`

ProcessBam: 
Don't touch this. Used to remove unmapped reads from the sorted bam file generated above. Select `FromFastq` if your input is a fastq file. If input was bam, select `False`. Will output paired fastq files pertaining to unmapped reads pertaining to 'hypothetical' or 'microbial reads'

##### Read Classification
KrakenClassification: 
Activate to perform kraken classification. Number of threads is specified under `threads`. `ConfidenceScore` is used to set a more stringent threshold for classification: 0 = least, 1 = most. 

KrakenSummaries: 
Activate to generate clean Kraken datatables with classified taxa and number of associated reads and plots. `GenusReadThreshold` is used to set a read threshold for genus heat-maps. `SpeciesReadThreshold` is used to set a read threshold for species heat-map and `StratThreshold` is used to set a read threshold for the faceted species plots. `KrakenDbStandard`: set True is the standard Kraken databases are used, set False if the Struo GTDB database was used

ExtractKrakenTaxa: 
Activate if you would like to extract Kraken classified microbial reads. `taxon_choice`: input should be a numbered string specific a [taxid](https://www.ncbi.nlm.nih.gov/taxonomy). For example, if you wanted to extract all classified bacteria, input "2". This feature is useful if you are interested in specific taxa or groups, or if a large bulk of unmapped reads are unclassified and you are unsure of where they are coming from. However, this can thin out your dataset making it unsuitable for metagenome assembly.

BrackenReestimation: 
Bracken should be run if you would like to infer taxonomic abundance from the Kraken classified reads. `BrakenDb`: specifies the path to a Bracken indexed database. `ClassificationLvl`: Specify the classification level, "S" = species. PlotThreshold: set read filter for plots. 

MetaPhlAnClassification: 
Perform read classification with a marker gene based approach with metaphlan3. `Database`: specify the MetaPhlAn3 database path. `CleanMetaphlanReport`: Generate a clean metaphlan report. 

##### Read Functional Profiling
TBF

##### Metagenome Assembly
MetagenomeAssm:
Activate if you would like to reconstruct metagenome assembled genomes (MAGs). `UseKrakenExtracted`: activate if you would like to use the Kraken classified reads extracted in the previous step as input for metagenome assembly. This often helps to reduce the complexity of assembly and sometimes helps produce less contaminated genome bins. 

MetagenomeBinning:
Activate to place the final contigs produced in MetagenomeAssm into genome bins. `MinimumContigLength`: set the minimum contig length (required to be >1500) 

CheckmBinQA: 
Activate to perform quality assurance on genome bins

FIN!





