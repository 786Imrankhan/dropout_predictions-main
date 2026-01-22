# Base image
FROM continuumio/miniconda3:latest

# Prevent interactive prompts
ENV DEBIAN_FRONTEND=noninteractive

# Configure conda for speed & correctness
RUN conda config --set channel_priority strict && \
    conda config --add channels conda-forge

# Install mamba (FAST solver)
RUN conda install -n base -y mamba && \
    conda clean -afy

# Install R and packages (FAST)
RUN mamba install -n base -y \
    r-base=4.1.2 \
    r-rmarkdown \
    r-knitr \
    r-kableextra \
    r-tidyverse=1.3.1 && \
    conda clean -afy

# Default command
CMD ["R"]