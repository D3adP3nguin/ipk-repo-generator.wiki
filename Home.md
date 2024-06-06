# Welcome to the ipk-repo-generator Wiki

## Overview

This wiki provides detailed documentation for the ipk-repo-generator scripts and GitHub Actions workflow.

## Scripts Details

- [compress_packages.sh](https://github.com/D3adP3nguin/ipk-repo-generator/wiki/Script-Details/compress_packages.sh)
- [generate_manifest.sh](https://github.com/D3adP3nguin/ipk-repo-generator/wiki/Script-Details/generate_manifest.sh)
- [generate_matrix_paths.sh](https://github.com/D3adP3nguin/ipk-repo-generator/wiki/Script-Details/generate_matrix_paths.sh)
- [generate_packages.sh](https://github.com/D3adP3nguin/ipk-repo-generator/wiki/Script-Details/generate_packages.sh)
- [repo_setup.sh](https://github.com/D3adP3nguin/ipk-repo-generator/wiki/Script-Details/repo_setup.sh)
- [sign_packages.sh](https://github.com/D3adP3nguin/ipk-repo-generator/wiki/Script-Details/sign_packages.sh)
- [upload_to_s3.sh](https://github.com/D3adP3nguin/ipk-repo-generator/wiki/Script-Details/upload_to_s3.sh)

## GitHub Actions Workflow

- [Get Names](https://github.com/D3adP3nguin/ipk-repo-generator/wiki/01-%E2%80%90-GitHub-Actions-Workflow#get-names)
- [Install Dependencies](https://github.com/D3adP3nguin/ipk-repo-generator/wiki/01-%E2%80%90-GitHub-Actions-Workflow#install-dependencies)
- [Create Necessary Directories](https://github.com/D3adP3nguin/ipk-repo-generator/wiki/01-%E2%80%90-GitHub-Actions-Workflow#create-necessary-directories)
- [Copy Precompiled Usign Binary](https://github.com/D3adP3nguin/ipk-repo-generator/wiki/01-%E2%80%90-GitHub-Actions-Workflow#copy-precompiled-usign-binary)
- [Set Execute Permissions for Usign](https://github.com/D3adP3nguin/ipk-repo-generator/wiki/01-%E2%80%90-GitHub-Actions-Workflow#set-execute-permissions-for-usign)
- [Copy Precompiled IPKs](https://github.com/D3adP3nguin/ipk-repo-generator/wiki/01-%E2%80%90-GitHub-Actions-Workflow#copy-precompiled-ipks)
- [Generate Packages File](https://github.com/D3adP3nguin/ipk-repo-generator/wiki/01-%E2%80%90-GitHub-Actions-Workflow#generate-packages-file)
- [Compress Packages File](https://github.com/D3adP3nguin/ipk-repo-generator/wiki/01-%E2%80%90-GitHub-Actions-Workflow#compress-packages-file)
- [Generate Packages Manifest](https://github.com/D3adP3nguin/ipk-repo-generator/wiki/01-%E2%80%90-GitHub-Actions-Workflow#generate-packages-manifest)
- [Sign Packages File](https://github.com/D3adP3nguin/ipk-repo-generator/wiki/01-%E2%80%90-GitHub-Actions-Workflow#sign-packages-file)
- [Prepare Files for Zipping](https://github.com/D3adP3nguin/ipk-repo-generator/wiki/01-%E2%80%90-GitHub-Actions-Workflow#prepare-files-for-zipping)
- [Zip Files](https://github.com/D3adP3nguin/ipk-repo-generator/wiki/01-%E2%80%90-GitHub-Actions-Workflow#zip-files)
- [Upload Individual Artifacts](https://github.com/D3adP3nguin/ipk-repo-generator/wiki/01-%E2%80%90-GitHub-Actions-Workflow#upload-individual-artifacts)
- [Download All Artifacts](https://github.com/D3adP3nguin/ipk-repo-generator/wiki/01-%E2%80%90-GitHub-Actions-Workflow#download-all-artifacts)
- [Organize and Upload to S3](https://github.com/D3adP3nguin/ipk-repo-generator/wiki/01-%E2%80%90-GitHub-Actions-Workflow#organize-and-upload-to-s3)
- [Create Master ZIP File](https://github.com/D3adP3nguin/ipk-repo-generator/wiki/01-%E2%80%90-GitHub-Actions-Workflow#create-master-zip-file)
- [Upload Master ZIP File](https://github.com/D3adP3nguin/ipk-repo-generator/wiki/01-%E2%80%90-GitHub-Actions-Workflow#upload-master-zip-file)

## Environment Variables and Secrets

- [Environment Variables](https://github.com/D3adP3nguin/ipk-repo-generator/wiki/02-%E2%80%90-Environment-Variables-and-Secrets)
