OPKG Deps Repo Crafting
Repository Overview
This repository contains scripts and configuration files for generating, compressing, signing, and uploading IPK repository files for OpenWRT
devices. The repository also includes a GitHub Actions workflow to automate these tasks and upload the generated files to an S3 bucket.


* `Directory Structure`
* `scripts/ : Contains all the shell scripts used in the GitHub Actions workflow.`
* `devices/ : Directory structure for different devices, firmware versions, and categories.`
* `output/ : Temporary directory created during the workflow to store generated files.`
* `to_zip/ : Temporary directory created during the workflow to store files before zipping.`
* `master/ : Temporary directory used for organizing files before uploading to S3.`
* `master_repo/ : Temporary directory used for creating the master ZIP file.`

Workflow
The workflow is defined in the generate_repo.yaml file and is triggered on push events for .ipk files or manually via the
workflow_dispatch event.
Scripts:
1. generate_packages.sh
2. compress_packages.sh
3. generate_manifest.sh
4. sign_packages.sh
5. upload_to_s3.sh
6. repo_setup.sh (initial setup script, if needed)
Connect your Github account
Usage
To trigger the workflow, push .ipk files to the repository or manually dispatch the workflow via the GitHub Actions interface.