## Obtaining the SRA Run Table from NCBI

TEPEAK requires an SRA Run Table file to download and process sequencing data from NCBI's Sequence Read Archive.

### Steps to Download

1. Go to the [NCBI SRA website](https://www.ncbi.nlm.nih.gov/sra)
2. Search for your organism or project of interest (e.g., "Escherichia coli transposon")
3. In the filters select, Source: DNA, Type: Genome:, Library Layout: paired, Platform: Illumina, Strategy: Genome, File Type: fastq
4. Select the runs you want to include in your analysis using the checkboxes
5. Click the **"Send to:"** dropdown at the top of the results
6. Select **"File"** as the destination
7. Choose **"RunInfo"** as the format
8. Click **"Create File"** to download


<img width="888" height="413" alt="Screenshot 2025-11-02 at 1 23 39 PM" src="https://github.com/user-attachments/assets/bdee7eb8-71a8-4db2-89ca-2a8855568995" />



### Using in TEPEAK

Place the downloaded `SraRunTable.txt` in your project directory and reference it in your `config.yaml`: