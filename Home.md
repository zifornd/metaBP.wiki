## What is Microbiome? 

Micro-organisms are found in every environment on earth, including the air, water, soil, plants, and animals. A microbiome is a collection of microbes living in a specific environment. A microbiome includes bacteria, viruses, fungi, and other microorganisms.  

These microbes have tremendous potential to impact our physiology, both in health and in disease. They contribute metabolic functions, protect against pathogens, help our immune system develop, and, through these basic functions, affect directly or indirectly most of our physiological functions. The benefits of studying metagenome include a more comprehensive understanding of the diversity and function of microbial communities, as well as the identification of new microorganisms and genes. By studying a particular microbiome, scientists can better understand the impact of human activities or any external factors on that environment. Thus, it is important to study the microbiome. 

## How to study microbiome?

Microbiome study typically starts with the study of genetic material such as DNA or RNA of the microbiome. Metagenomics is defined as the direct genetic analysis of genomes contained within an environmental sample.  Conventional sequencing begins with a culture of identical cells as a source of DNA. However, early metagenomic studies revealed that there are probably large groups of microorganisms in many environments that cannot be cultured and thus cannot be sequenced. These early studies focused on 16S ribosomal rRNA sequences which are relatively short, often conserved within a species, and generally different between species. Many 16S rRNA sequences have been found which do not belong to any known cultured species, indicating that there are numerous non-isolated organisms. These surveys of ribosomal RNA genes taken directly from the environment revealed that cultivation based methods find less than 1% of the bacterial and archaeal species in a sample. Much of the interest in metagenomics comes from these discoveries that showed that most microorganisms had previously gone unnoticed.  

Shotgun metagenomic sequencing involves randomly fragmenting DNA into many small pieces, much like a shotgun would break something up into many pieces. These fragmented pieces of DNA are then sequenced, and their DNA sequences are stitched back together using bioinformatics to identify the species and genes present in the sample. Unlike 16S rRNA sequencing, shotgun metagenomic sequencing can read all genomic DNA in a sample, rather than just one specific region of DNA. For microbiome studies, this means that shotgun sequencing can identify and profile bacteria, fungi, viruses, and many other types of microorganisms at the same time. Shotgun metagenome sequencing provides more information than 16S rRNA sequencing and thus it is usually preferred over 16s rRNA sequencing. 


## Metagenomics Case Study 

Shotgun metagenomic approaches enable genomic analyses of all microbes within, for example, environmental or host-associated microbiome communities. Since most bacteria cannot be cultured, isolated, and individually sequenced, reference databases for microbial genomes are often incomplete. Thus, one of the main tasks in metagenomic data analysis is to reconstruct the individual genomes directly from the given mixture of metagenomic reads. Shotgun metagenomic approaches enable genomic analyses of all microbes within, for example, environmental or host-associated microbiome communities. Since most bacteria cannot be cultured, isolated, and individually sequenced, reference databases for microbial genomes are often incomplete. Thus, one of the main tasks in metagenomic data analysis is to reconstruct the individual genomes directly from the given mixture of metagenomic reads.  

A typical reference-independent metagenomic workflow consists of preprocessing raw reads, assembly, and binning to generate so-called metagenome assembled genomes (MAGs), as well as taxonomic and functional annotation of MAGs. 

The basic steps typically involved in metagenomic workflow are: - 

* **Quality Check**-The quality of the input raw reads are checked and then unwanted parts of reads like low quality bases, artifacts, contaminants are removed. Then the quality of the trimmed reads is checked again. This step is taken to ensure that the quality of the read is good. 

* **Assembly**- Assembly is the process of combining sequence reads into contiguous stretches of DNA called contigs, based on sequence similarity between reads. The consensus sequence for a contig is either based on the highest-quality nucleotide in any given read at each position or based on majority rule. Two strategies can be employed for metagenomics samples: reference-based assembly (co-assembly), and de novo assembly. The sequence assembly process is needed because modern DNA sequencing technology cannot read whole genomes in one step. Subsequently, the quality of metagenome assemblies is evaluated. 

* **Binning**- Binning is the process of grouping reads or contigs and assigning them to individual genome. Binning methods can be based on either compositional features or alignment (similarity), or both. Subsequently, the quality of metagenome bins is evaluated. 

* **Taxonomic classification of reads and assemblies**- Taxonomic sequence classifiers are used to classify all input reads by aligning or matching the information content in reads to databases. The resulting matches or alignments are interpreted to provide taxonomic annotations per reads. Also, the abundance of each bin is counted. 

* **Functional annotation**- Functional annotation involves attaching biological information to genomic elements, by determining which biochemical and biological functions they have, the regulatory and interaction networks they participate in, and their expression. 



## Selection and benchmarking of tools 

Metagenomics requires several tools for processing and analyzing raw sequencing data. There are already numerous open-source tools available for processing each step. Thus, there is a need to benchmark and select the suitable tools for each step. 

The existing tools which can be used for each task are shortlisted. Then the pros and cons of each tool and other factors like flexibility, efficiency, scalability, popularity, frequent updates made to the tool are evaluated. Keeping all these factors in mind, for each step tools are shortlisted and benchmarked.  

 
## Creating an automated benchmarking pipeline 

Once the benchmarking of the tools is done then the next step is to create an automated pipeline wherein a user can give an input sample file and in turn get the desired output files without the user having to do anything himself. For this purpose, the nf-core/mag pipeline was enhanced by including the selected tools to make it a benchmarking pipeline and the customized benchmarking pipeline is named MetaBP. 

**MetaBP** is a best practice benchmarking pipeline for QC, assembly, binning, and annotation of metagenomes. The pipeline is built using Nextflow, a reactive workflow framework and a programming DSL to run tasks across multiple compute infrastructures in a very portable manner. It uses Docker/Singularity containers making installation trivial and results highly reproducible. The Nextflow DSL2 implementation of this pipeline uses one container per process which makes it much easier to maintain and update software dependencies.  
  


The pipeline currently performs the following:  

* The raw FASTQ sample short reads are taken as input along with a sample metadata file in csv format. 

* The quality of the raw reads is checked using FASTQC and accordingly trimming and adaptor removal is done using  Cutadapt and Trimmomatic and again QC is done for the trimmed reads using FASTQC.  

* A MultiQC report is generated having the FASTQC reports of all the samples along with the versions of each tool used in the pipeline and the overall workflow summary. 

* The taxonomy is assigned to the trimmed reads using Kraken2.  

* The graphical representation of the taxonomic classifications from Kraken2 is generated using Krona. 

* Then assembly is performed using MEGAHIT and SPAdes, and the quality of assembled genomes is checked using Quast. 

* The protein-coding genes associated with the assembled genomes are predicted using Prodigal.  

* Metagenome binning are performed using METABAT2, and the quality of the genome bins is checked using Busco.  

* Taxonomic classification of bins is done using GTDB-Tk and/or Sourmash.  

* The pipeline creates intermediate outputs in the ‘Intermediate_Outputs’ directory and main results in the ‘Results’ directory specified.


Once the MetaBP pipeline run is complete, the user can easily navigate to the 'Results' directory and visualize and analyze the data.


For getting more information on the pipeline run summary for e.g., the total time in which the pipeline run got completed or the time and memory consumed for each process, the user can check the 'execution_report.html' file in the 'pipeline_run' directory.
