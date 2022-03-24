### Accessing the Configuration File
Clone the pipeline according to the readme documentation. Navigate to the configuration file located in `config/config.yaml` using your preferred text editor. Here the parameters of the pipeline are adjusted to meet your analysis goals. Details of each parameter within the configuration file will be explained below. Note that brief explanations are also shown in the config.yaml file.

##### QC + Processing
Quality Control of read sequences

`samples:` 
Here, provide a `path/to/your/sample.tsv` list stored under the `config` directory as a tab delimited (TSV) file. Example of sample list is provided in the examples. 

`kraken_db_location:`
MINUUR requires a KRAKEN2 database to perform read classification and extraction of classified reads. Here, provide a path to the location of where the Kraken2 database is located relative to the configuration file. For example, if you installed the Kraken2 database to the resources directory (good practice), the path location will be `../resources/kraken_db`. This option is left flexible if the user is using a server with precompiled databases.

`input_type:`
Here, specify what input type your data is using True or False. If your data is a fastq input, then `fastq: True`, if your data is BAM, then `bam:true`. Note, only one of `fastq` or `bam` can be true.

`QC:` 
Only applicable if your input is fastq format. `Activate: True` will perform QC with FastQC and trimming with CutAdapt. `CutadaptParams` specifies the trimming parameters to be used on the data. The default given in the config file is `"--minimum-length 50 -q 30"` which will remove sequences <50bp and <30 phred score. 

`RemoveHostFromFastqGz:` 
Only applicable if your input is fastq format. This step will extract the residual reads from a host in question. Number of threads are specified with `threads`. Path to an indexed bowtie2 host genome should be provided under `ContaminantIndex`. For example, if your indexed host genome is located in the `resources` directory, provide a path like so: `ContaminantIndex: ../resources/your_host_genome/host_genome_idx`. `AlignmentSensitivity` specifies the alignment type and sensitivity your desire. Options are: 
* `"--very-fast-local"` --> Least sensitive alignment
* `"--fast-local"`
* `"--sensitive-local"`
* `"--very-sensitive-local"` --> Most sensitive alignment
Global alignment can also be set as follows: 
* `"--very-fast-global"` --> Least sensitive alignment
* `"--fast-global"`
* `"--sensitive-global"`
* `"--very-sensitive-global"` --> Most sensitive alignment

Our Ae. aegypti study was performed with `"--sensitive-local"`.

`ProcessBam:`
`Activate: True` should always be True. This parameter removes unmapped reads from the sorted bam file generated above. Select `FromFastq` if your input is a fastq file. If input is bam, select `False`. This step will output paired fastq files pertaining to unmapped reads from your organism of choice. 

##### Read Classification

`KrakenClassification:`
Activate if you wish to perform a kraken classification on your unmapped reads. Number of threads is specified under `threads`. `ConfidenceScore` is used to set a stringent threshold for classification: 0 = least, 1 = most. 

`KrakenSummaries:` 
Activate to generate Hadley Wickham Style clean Kraken data-tables with classified taxa and number of associated reads and plots. `GenusReadThreshold` is used to set a read threshold for genus heat-maps. `SpeciesReadThreshold` is used to set a read threshold for species heatmap and `StratThreshold` is used to set a read threshold for the faceted species plots. `KrakenDbStandard`: set True if the standard Ben Langmead Kraken databases were installed, set False if the Struo GTDB database was used. 

`ExtractKrakenTaxa:`
Activate if you would like to extract Kraken classified microbial reads. `taxon_choice`: input should be a numbered string specific to a [taxid](https://www.ncbi.nlm.nih.gov/taxonomy). For example, if you wanted to extract all classified bacteria, input "2". This feature is useful if you are interested in specific taxa or groups, or if a large bulk of unmapped reads are unclassified. However, this can thin out your dataset making it unsuitable for metagenome assemblies.

`BrackenReestimation:`
Bracken should be run if you would like to infer taxonomic abundance from the Kraken2 classified reads. `BrakenDb`: specifies the path to a Bracken indexed database. For example, if your Ben Langmead databases were installed to the resources directory of MINUUR, the pathway will be specified using `../resources/kraken_db/`. `ClassificationLvl`: specifies the classification level to redistribute the reads to: for example "S" = species, "G" = genus etc. PlotThreshold: sets a read filter for the plots. 

MetaPhlAnClassification: 
Perform read classification with a marker gene based approach with Metaphlan3. `Database`: specify the MetaPhlAn3 database path. `CleanMetaphlanReport`: Generate a clean metaphlan report. 

##### Read Functional Profiling

`HumannAnalysis:`
`NTDatabase`: specify the path to the chocophlan database. For example, if you installed the chocophlan database to the resources directory, this is specified using `../resources/name_of_chocophlan_db/
`ProtDatabase`: Specify the path to the uniref database. For example, if you installed the uniref database to the resources directory, this is specified using `../resources/name_of_uniref_db/
`Threads`: Specify the number of threads to use

`RenameHumannGeneNames:`
`Activate: True` will rename the classified gene families to UniRef90 or other annotations. The user must provide a utility mapping file located in the HUMAnN3 repository located [here](https://github.com/biobakery/humann#humann_infer_taxonomy)

`GetBiologicalProcess:`
`Process:` Use this to specify a specific function you are interested in. Will extract genes using regex pattern matching to extract genes of interest from the HUMAnN3 output. For example, if you are interested in secretion systems, type "secretion system"

##### Metagenome Assembly
MetagenomeAssm:
Activate if you would like to see if metagenome assembled genomes (MAGs) can be reconstructed. `UseKrakenExtracted`: activate to use the Kraken classified reads extracted in the previous step as input for metagenome assembly. This often helps to reduce the complexity of assembly and can help produce less contaminated genome bins. However, this reduces the likelihood of recovering novel bacterial genomes. 

MetagenomeBinning:
Activate to place the final contigs produced in MetagenomeAssm into genome bins. `MinimumContigLength`: set the minimum contig length (required to be >1500) 

CheckmBinQA: 
Activate to perform quality assurance on genome bins

FINISHED!





