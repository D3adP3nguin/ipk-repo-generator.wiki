```markdown
# GitHub Actions Scripts

## Scripts

### [generate_matrix_paths.sh](https://github.com/D3adP3nguin/ipk-repo-generator/blob/main/scripts/generate_matrix_paths.sh)

**Description:**

This script generates a list of directory paths that match the pattern `devices/*/*/*/*`. The generated paths are printed with the necessary indentation so that they can be directly copied and pasted into the matrix section of a GitHub Actions YAML file.

**Usage:** `./scripts/generate_matrix_paths.sh`

### [generate_packages.sh](https://github.com/D3adP3nguin/ipk-repo-generator/blob/main/scripts/generate_packages.sh)

**Description:**

This script generates the Packages file by extracting control information from IPK files located in a specified directory. It processes each IPK file, extracts its control information, and appends this information to the Packages file. The script also adds tags to the description field based on the category (curated or supported).

**Usage:** `./scripts/generate_packages.sh <device> <fw> <flavor> <category>`

### [compress_packages.sh](https://github.com/D3adP3nguin/ipk-repo-generator/blob/main/scripts/compress_packages.sh)

**Description:**

This script compresses the Packages file using gzip to create a `Packages.gz` file. It ensures the Packages file exists before attempting to compress it and verifies the compression was successful.

**Usage:** `./scripts/compress_packages.sh <device> <fw> <flavor> <category>`

### [generate_manifest.sh](https://github.com/D3adP3nguin/ipk-repo-generator/blob/main/scripts/generate_manifest.sh)

**Description:**

This script generates the `Packages.manifest` file by extracting and listing all files in the IPK packages. It processes each IPK file in the specified directory, extracts the files from the `data.tar.gz` archive within the IPK, and appends the file list to the `Packages.manifest` file.

**Usage:** `./scripts/generate_manifest.sh <device> <fw> <flavor> <category>`

### [sign_packages.sh](https://github.com/D3adP3nguin/ipk-repo-generator/blob/main/scripts/sign_packages.sh)

**Description:**

This script signs the Packages file using the Usign utility. It creates a temporary key file from the Usign private key provided via an environment variable, ensures the Packages file exists, and then uses Usign to generate a signature file.

**Usage:** `./scripts/sign_packages.sh <device> <fw> <flavor> <category>`

### [upload_to_s3.sh](https://github.com/D3adP3nguin/ipk-repo-generator/blob/main/scripts/upload_to_s3.sh)

**Description:**

This script uploads the generated files in the artifacts directory to the specified S3 bucket. It organizes the files based on device, firmware version, flavor, and category, and then uploads them using the AWS CLI.

**Usage:** `./scripts/upload_to_s3.sh`

### [repo_setup.sh](https://github.com/D3adP3nguin/ipk-repo-generator/blob/main/scripts/repo_setup.sh)

**Description:**

This script sets up the necessary directory structure for the specified device, firmware version, flavor, and category. It then copies the precompiled Usign binary and IPK files into the appropriate directories.

**Usage:** `./scripts/repo_setup.sh <device> <fw> <flavor> <category>`
```