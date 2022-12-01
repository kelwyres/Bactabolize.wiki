The easiest way to install Bactabolize is via a conda environment. You can install conda as descrbed [here](https://conda.io/projects/conda/en/latest/user-guide/install/index.html). Then follow the steps below to create a conda environment for Bactabolize. Alternatively, [mamba](https://anaconda.org/conda-forge/mamba) can be used in place of conda, which allows for a faster install.

```bash
# Create and activate environment
conda create -n bactabolize -y -c scwatts -c bioconda -c conda-forge 'bactabolize==0.1.0'
conda activate bactabolize

# Create draft model
bactabolize draft_model \
    --assembly_fp input_assembly.fasta \
    --ref_genes_fp reference_model_genes.ffn \
    --ref_proteins_fp reference_model_genes.faa \
    --ref_model_fp reference_model.json \
    --biomass_reaction_id YOUR_BIOMASS_ID \
    --media_type m9 \
    --atmosphere_type aerobic \
    --min_coverage 25 \
    --min_pident 80 \
    --output_fp input_assembly

# Run FBA
bactabolize fba \
    --model_fp input_assembly_model.json \
    --fba_spec_fp FBA_spec_files/M9_media_spec.json \
    --output_fp input_assembly_model_FBA.tsv \
    --fba_open_value -20
```