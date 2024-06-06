OPKG Deps Repo Crafting
Repository Overview
This repository contains scripts and configuration files for generating, compressing, signing, and uploading IPK repository files for OpenWRT
devices. The repository also includes a GitHub Actions workflow to automate these tasks and upload the generated files to an S3 bucket.


## Directory Structure
* `scripts/ : Contains all the shell scripts used in the GitHub Actions workflow.`
* `devices/ : Directory structure for different devices, firmware versions, and categories.`
* `output/ : Temporary directory created during the workflow to store generated files.`
* `to_zip/ : Temporary directory created during the workflow to store files before zipping.`
* `master/ : Temporary directory used for organizing files before uploading to S3.`
* `master_repo/ : Temporary directory used for creating the master ZIP file.`