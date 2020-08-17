# Frequently asked question by my fellow bioinformaticians on this pipeline

## What is cold storage?

On most clusters, a difference is being made between repositories designed to IO-intensive computations (hot storage), and repositories designed to archive (cold storage). Locally, system administrators allow (or not) the users to compute on archive-designed repositories.

Yet, copying all your fastq files at once before starting to work is time consuming and requires two copies of all your fastq files at the beginning of your work. Let Snakemake handle both copy creation and removal. This will save you time!

## I have seen a typo/coding error.

You should not. I am very happy to improve myself, this code, and to help you get more confidence in yourself. You have found a mistake? Open an issue. CHEERS and THANK YOU!

## I want to change/add/replace anything in your code. Can I?

You can open an issue, or fork this git repository, and make your own path. You are likely to have very good reasons to do so. Who knows, maybe you'll make a pull request?

# Frequently asked questions by my fellow biologists on this pipeline

## Why Fastp and not Trimmomatic + FastQC

Fot its ease of use.

1.  Fastp performs both pre and post trimming quality controls. It also runs the timming itself. It is a gain of time and a reduce of installation.
2.  Timmomatic and FastP have identical results when their parameters are set alike.
3.  FastP is faster than Trimmomatic, faster than FastQC.
