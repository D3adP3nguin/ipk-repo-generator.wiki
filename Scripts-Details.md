### Parent Page

```markdown
# GitHub Actions Scripts

## generate_matrix_paths.sh

**Description:**

This script generates a list of directory paths that match the pattern `devices/*/*/*/*`. The generated paths are printed with the necessary indentation so that they can be directly copied and pasted into the matrix section of a GitHub Actions YAML file.

**Usage:** `./scripts/generate_matrix_paths.sh`

For more details, see the [generate_matrix_paths.sh](generate_matrix_paths.md) page.

## generate_packages.sh

**Description:**

This script generates the Packages file by extracting control information from IPK files located in a specified directory. It processes each IPK file, extracts its control information, and appends this information to the Packages file. The script also adds tags to the description field based on the category (curated or supported).

**Usage:** `./scripts/generate_packages.sh <device> <fw> <flavor> <category>`

For more details, see the [generate_packages.sh](generate_packages.md) page.

## compress_packages.sh

**Description:**

This script compresses the Packages file using gzip to create a `Packages.gz` file. It ensures the Packages file exists before attempting to compress it and verifies the compression was successful.

**Usage:** `./scripts/compress_packages.sh <device> <fw> <flavor> <category>`

For more details, see the [compress_packages.sh](compress_packages.md) page.

## generate_manifest.sh

**Description:**

This script generates the `Packages.manifest` file by extracting and listing all files in the IPK packages. It processes each IPK file in the specified directory, extracts the files from the `data.tar.gz` archive within the IPK, and appends the file list to the `Packages.manifest` file.

**Usage:** `./scripts/generate_manifest.sh <device> <fw> <flavor> <category>`

For more details, see the [generate_manifest.sh](generate_manifest.md) page.

## sign_packages.sh

**Description:**

This script signs the Packages file using the Usign utility. It creates a temporary key file from the Usign private key provided via an environment variable, ensures the Packages file exists, and then uses Usign to generate a signature file.

**Usage:** `./scripts/sign_packages.sh <device> <fw> <flavor> <category>`

For more details, see the [sign_packages.sh](sign_packages.md) page.

## upload_to_s3.sh

**Description:**

This script uploads the generated files in the artifacts directory to the specified S3 bucket. It organizes the files based on device, firmware version, flavor, and category, and then uploads them using the AWS CLI.

**Usage:** `./scripts/upload_to_s3.sh`

For more details, see the [upload_to_s3.sh](upload_to_s3.md) page.

## repo_setup.sh

**Description:**

This script sets up the necessary directory structure for the specified device, firmware version, flavor, and category. It then copies the precompiled Usign binary and IPK files into the appropriate directories.

**Usage:** `./scripts/repo_setup.sh <device> <fw> <flavor> <category>`

For more details, see the [repo_setup.sh](repo_setup.md) page.
```

### Child Pages

#### generate_matrix_paths.md

```markdown
# generate_matrix_paths.sh

## Description

This script generates a list of directory paths that match the pattern `devices/*/*/*/*`. The generated paths are printed with the necessary indentation so that they can be directly copied and pasted into the matrix section of a GitHub Actions YAML file.

## Usage

```bash
./scripts/generate_matrix_paths.sh
```

## Script Breakdown

### Output the Current Directory

```bash
echo "Current directory: $(pwd)"
```

**Explanation:**

- **Current Directory:** Prints the current working directory for debugging purposes.

### List Directories

```bash
paths=$(ls -d devices/*/*/*/* 2>/dev/null)
```

**Explanation:**

- **List Directories:** Uses the `ls -d` command to list directories that match the `devices/*/*/*/*` pattern. Any errors (e.g., if no directories match the pattern) are redirected to `/dev/null` to suppress them.

### Output the Generated Paths

```bash
echo "Generated paths:"
echo "$paths" | while read -r path; do
    echo "          - ${path}"
done
```

**Explanation:**

- **Print Paths:** Prints each path with the necessary indentation so that they can be directly copied into the matrix section of a GitHub Actions YAML file.

## Detailed Usage Instructions

### Navigate to the Repository Root

Ensure you are in the root directory of your repository.

```bash
cd /path/to/your/repository
```

### Run the Script

Execute the script to generate the list of directory paths.

```bash
./scripts/generate_matrix_paths.sh
```

### Copy and Paste

The script will output a list of paths that match the specified directory structure. Each path will be printed with the necessary indentation.

**Example output:**

```plaintext
Generated paths:
        - devices/Device1/fw1/enterprise/curated
        - devices/Device1/fw1/enterprise/supported
        - devices/Device1/fw1/home/curated
        - devices/Device1/fw1/home/supported
        - devices/Device1/fw1/privacyui/curated
        - devices/Device1/fw1/privacyui/supported
        - devices/Device1/fw2/enterprise/curated
        - devices/Device1/fw2/enterprise/supported
        - devices/Device1/fw2/privacyui/curated
        - devices/Device1/fw2/privacyui/supported
        - devices/Device2/fw1/enterprise/curated
        - devices/Device2/fw1/enterprise/supported
        - devices/Device2/fw1/home/curated
        - devices/Device2/fw1/home/supported
        - devices/Device2/fw1/privacyui/curated
        - devices/Device2/fw1/privacyui/supported
```

Copy the generated paths from the script output and paste them into the path array of the matrix configuration in your `generate_repo.yaml` file.

## Integration with GitHub Actions

After obtaining the paths, you can include them in your GitHub Actions matrix configuration as follows:

```yaml
strategy:
  matrix:
    path:
      - devices/Device1/fw1/enterprise/curated
      - devices/Device1/fw1/enterprise/supported
      - devices/Device1/fw1/home/curated
      - devices/Device1/fw1/home/supported
      - devices/Device1/fw1/privacyui/curated
      - devices/Device1/fw1/privacyui/supported
      - devices/Device1/fw2/enterprise/curated
      - devices/Device1/fw2/enterprise/supported
      - devices/Device1/fw2/privacyui/curated
      - devices/Device1/fw2/privacyui/supported
      - devices/Device2/fw1/enterprise/curated
      - devices/Device2/fw1/enterprise/supported
      - devices/Device2/fw1/home/curated
      - devices/Device2/fw1/home/supported
      - devices/Device2/fw1/privacyui/curated
      - devices/Device2/fw1/privacyui/supported
```

By following this process, you can ensure that your GitHub Actions workflow dynamically includes all relevant paths for building and processing.
```

#### generate_packages.md

```markdown
# generate_packages.sh

## Description

This script generates the Packages file by extracting control information from IPK files located in a specified directory. It processes each IPK file, extracts its control information, and appends this information to the Packages file. The script also adds tags to the description field based on the category (curated or supported).

## Usage

```bash
./scripts/generate_packages.sh <device> <fw> <flavor> <category>
```

### Parameters

- **device:** Device identifier (e.g., Device1)
- **fw:** Firmware version (e.g., fw1)
- **flavor:** Flavor of the firmware (e.g., enterprise)
- **category:** Package category (e.g., curated)

## Script Breakdown

### Function to Extract Control Information from IPK

```bash
extract_control_from_ipk() {
    ipk_file=$1
    output_file=$2
    category=$3
    filename=$(basename "$ipk_file")
    echo "Processing IPK file: $ipk_file"
    # Decompress the IPK file (gzip compressed)
    gzip -d -c "$ipk_file" > temp.tar
    if [ $? -ne 0 ]; then
        echo "Error: Failed to decompress $ipk_file"
        exit 1
    fi
    # Extract control.tar.gz from the tar archive
    tar --strip-components=1 -xf temp.tar ./control.tar.gz
    if [ $? -ne 0 ]; then
        echo "Error: Failed to extract control.tar.gz from $ipk_file"
        rm temp.tar
        exit 1
    fi
    # Extract control file from control.tar.gz
    control_file=$(mktemp)
    tar -xzOf control.tar.gz ./control > "$control_file"
    if [ $? -ne 0 ]; then
        echo "Error: Failed to extract control file from control.tar.gz"
        rm temp.tar control.tar.gz
        exit 1
    fi


    # Add the appropriate tag to the Description field based on the category
    if [ "$category" == "curated" ]; then
        tag="[Linksys Curated]"
    elif [ "$category" == "supported" ]; then
        tag="[Linksys Supported]"
    else
        tag=""
    fi
    if [ -n "$tag" ]; then
        sed -i "s/^Description:/Description: $tag /" "$control_file"
    fi
    # Append the control file contents to the output file
    cat "$control_file" >> "$output_file"
    # Add the Filename field to the output file
    echo "Filename: $filename" >> "$output_file"
    # Clean up temporary files
    rm temp.tar control.tar.gz "$control_file"
    echo "" >> "$output_file" # Add an empty line between entries
}
```

**Explanation:**

- **Parameters:** `ipk_file` (the IPK file to process), `output_file` (the file to append control information to), `category` (the package category).
- **Process IPK file:** Decompresses the IPK file, extracts `control.tar.gz`, and then extracts the control file from `control.tar.gz`.
- **Add Tag:** Adds a tag to the Description field in the control file based on the category (curated or supported).
- **Append Control Information:** Appends the control file contents and the filename to the output file.
- **Cleanup:** Removes temporary files used during the process.

### Function to Generate Packages File

```bash
generate_packages() {
    ipk_dir=$1
    output_file=$2
    category=$3
    > "$output_file" # Empty the file before appending new data
    echo "Looking for IPK files in directory: $ipk_dir"
    # Find all IPK files in the directory and process each one
    find "$ipk_dir" -type f -name '*.ipk' | while read -r ipk; do
        extract_control_from_ipk "$ipk" "$output_file" "$category"
    done
    echo "Packages file generated at $output_file"
}
```

**Explanation:**

- **Parameters:** `ipk_dir` (directory containing IPK files), `output_file` (file to write the Packages information to), `category` (package category).
- **Initialize Output File:** Empties the output file before appending new data.
- **Process IPK Files:** Finds all IPK files in the specified directory and processes each one using the `extract_control_from_ipk` function.
- **Completion Message:** Prints a message indicating that the Packages file has been generated.

### Main Script Execution

```bash
device=$1
fw=$2
flavor=$3
category=$4
ipk_dir="./output/${device}/${fw}/${flavor}/${category}"
packages_file="${ipk_dir}/Packages"
generate_packages "$ipk_dir" "$packages_file" "$category"
# Verify that the Packages file is not empty
if [ ! -s "$packages_file" ]; then
    echo "Error: Packages file is empty or does not exist."
    exit 1
fi
```

**Explanation:**

- **Parameters:** The script expects four parameters: `device`, `fw`, `flavor`, and `category`.
- **Directories and Files:** Constructs the directory path (`ipk_dir`) and the output Packages file path (`packages_file`).
- **Generate Packages:** Calls the `generate_packages` function to create the Packages file.
- **Validation:** Checks if the Packages file is not empty, and exits with an error message if it is.

## Detailed Usage Instructions

### Navigate to the Repository Root

Ensure you are in the root directory of your repository.

```bash
cd /path/to/your/repository
```

### Run the Script

Execute the script with the required parameters.

```bash
./scripts/generate_packages.sh Device1 fw1 enterprise curated
```

### Verify Output

The script will generate a Packages file in the specified output directory (`./output/Device1/fw1/enterprise/curated`). Check the contents of this file to ensure it has been generated correctly.

```bash
cat ./output/Device1/fw1/enterprise/curated/Packages
```

### Example Run

**Command:**

```bash
./scripts/generate_packages.sh Device1 fw1 enterprise curated
```

**Output:**

```plaintext
Processing IPK file: ./output/Device1/fw1/enterprise/curated/somepackage.ipk
...
Packages file generated at ./output/Device1/fw1/enterprise/curated/Packages
```

**Packages File Content:**

```plaintext
Package: somepackage
Version: 1.0.0
Description: [Linksys Curated] Some package description
Filename: somepackage.ipk
...
```
```

#### compress_packages.md

```markdown
# compress_packages.sh

## Description

This script compresses the Packages file using gzip to create a `Packages.gz` file. It ensures the Packages file exists before attempting to compress it and verifies the compression was successful.

## Usage

```bash
./scripts/compress_packages.sh <device> <fw> <flavor> <category>
```

### Parameters

- **device:** Device identifier (e.g., Device1)
- **fw:** Firmware version (e.g., fw1)
- **flavor:** Firmware flavor (e.g., enterprise)
- **category:** Package category (e.g., curated)

## Script Breakdown

### Read Script Arguments

```bash
device=$1
fw=$2
flavor=$3
category=$4
```

**Explanation:**

- **device:** The device identifier.
- **fw:** The firmware version.
- **flavor:** The firmware flavor.
- **category:** The package category.

### Define Paths for Packages File and Compressed File

```bash
packages_file="./output/${device}/${fw}/${flavor}/${category}/Packages"
compressed_file="${packages_file}.gz"
```

**Explanation:**

- **packages_file:** Path to the Packages file that needs to be compressed.
- **compressed_file:** Path where the compressed `Packages.gz` file will be created.

### Check if the Packages File Exists

```bash
if [ ! -f "$packages_file" ]; then
    echo "Error: Packages file $packages_file does not exist."
    exit 1
fi
```

**Explanation:**

- **Existence Check:** Ensures that the Packages file exists before attempting to compress it. If the file does not exist, the script exits with an error message.

### Compress the Packages File

```bash
gzip -c "$packages_file" > "$compressed_file"
```

**Explanation:**

- **Compression:** Uses the `gzip` command to compress the Packages file and outputs it as `Packages.gz`.

### Check if Compression Was Successful

```bash
if [ $? -ne 0 ]; then
    echo "Error: Failed to compress $packages_file."
    exit 1
fi
```

**Explanation:**

- **Success Check:** Verifies that the compression command executed successfully. If it did not, the script exits with an error message.

### Output the Location and Contents of the Compressed File

```bash
echo "Packages.gz file generated at $compressed_file"
echo "Contents of Packages.gz file:"
gunzip -c "$compressed_file"
```

**Explanation:**

- **Location Output:** Prints the location where the `Packages.gz` file was created.
- **Contents Output:** Uses the `gunzip` command to print the contents of the compressed file for verification.

## Detailed Usage Instructions

### Navigate to the Repository Root

Ensure you are in the root directory of your repository.

```bash
cd /path/to/your/repository
```

### Run the Script

Execute the script with the required parameters.

```bash
./scripts/compress_packages.sh Device1 fw1 enterprise curated
```

### Verify Output

The script will compress the Packages file located in the specified directory (`./output/Device1/fw1/enterprise/curated`) and create a `Packages.gz` file. Check the contents of the compressed file to ensure it has been generated correctly.

```bash
gunzip -c ./output/Device1/fw1/enterprise/curated/Packages.gz
```

### Example Run

**Command:**

```bash
./scripts/compress_packages.sh Device1 fw1 enterprise curated
```

**Output:**

```plaintext
Packages.gz file generated at ./output/Device1/fw1/enterprise/curated/Packages.gz
Contents of Packages.gz file:
Package: somepackage
Version: 1.0.0
Description: [Linksys Curated] Some package description
Filename: somepackage.ipk
...
```
```

#### generate_manifest.md

```markdown
# generate_manifest.sh

## Description

This script generates the `Packages.manifest` file by extracting and listing all files in the IPK packages. It processes each IPK file in the specified directory, extracts the files from the `data.tar.gz` archive within the IPK, and appends the file list to the `Packages.manifest` file.

## Usage

```bash
./scripts/generate_manifest.sh <device> <fw> <flavor> <category>
```

### Parameters

- **device:** Device identifier (e.g., Device1)
- **fw:** Firmware version (e.g., fw1)
- **flavor:** Firmware flavor (e.g., enterprise)
- **category:** Package category (e.g., curated)

## Script Breakdown

### Function to Generate Packages Manifest

```bash
generate_packages_manifest() {
    ipk_dir=$1
    manifest_file=$2
    > "$manifest_file" # Empty the file before appending new

 data
    find "$ipk_dir" -type f -name '*.ipk' | while read -r ipk; do
        filename=$(basename "$ipk")
        temp_dir=$(mktemp -d)
        # Extract the data.tar.gz file
        tar -xOf "$ipk" ./data.tar.gz | tar -xz -C "$temp_dir"
        # List the files and add package metadata
        echo "Package: ${filename%.*}" >> "$manifest_file"
        find "$temp_dir" -type f | sed "s|$temp_dir||" >> "$manifest_file"
        echo "" >> "$manifest_file"
        rm -rf "$temp_dir"
    done
    echo "Packages.manifest file generated at $manifest_file"
}
```

**Explanation:**

- **Parameters:** `ipk_dir` (directory containing IPK files), `manifest_file` (file to write the manifest information to).
- **Initialize Output File:** Empties the manifest file before appending new data.
- **Process IPK Files:** Finds all IPK files in the specified directory and processes each one.
- **Extract and List Files:** Extracts the `data.tar.gz` file from each IPK, lists the files within it, and appends this information to the manifest file.
- **Cleanup:** Removes the temporary directory used during the extraction.

### Main Script Execution

```bash
device=$1
fw=$2
flavor=$3
category=$4
ipk_dir="./output/${device}/${fw}/${flavor}/${category}"
manifest_file="$ipk_dir/Packages.manifest"
generate_packages_manifest "$ipk_dir" "$manifest_file"
```

**Explanation:**

- **Parameters:** The script expects four parameters: `device`, `fw`, `flavor`, and `category`.
- **Directories and Files:** Constructs the directory path (`ipk_dir`) and the output manifest file path (`manifest_file`).
- **Generate Manifest:** Calls the `generate_packages_manifest` function to create the manifest file.

## Detailed Usage Instructions

### Navigate to the Repository Root

Ensure you are in the root directory of your repository.

```bash
cd /path/to/your/repository
```

### Run the Script

Execute the script with the required parameters.

```bash
./scripts/generate_manifest.sh Device1 fw1 enterprise curated
```

### Verify Output

The script will generate a `Packages.manifest` file in the specified directory (`./output/Device1/fw1/enterprise/curated`). Check the contents of this file to ensure it has been generated correctly.

```bash
cat ./output/Device1/fw1/enterprise/curated/Packages.manifest
```

### Example Run

**Command:**

```bash
./scripts/generate_manifest.sh Device1 fw1 enterprise curated
```

**Output:**

```plaintext
Packages.manifest file generated at ./output/Device1/fw1/enterprise/curated/Packages.manifest
```

**Packages.manifest File Content:**

```plaintext
Package: somepackage
/path/to/file1
/path/to/file2
...
```
```

#### sign_packages.md

```markdown
# sign_packages.sh

## Description

This script signs the Packages file using the Usign utility. It creates a temporary key file from the Usign private key provided via an environment variable, ensures the Packages file exists, and then uses Usign to generate a signature file.

## Usage

```bash
./scripts/sign_packages.sh <device> <fw> <flavor> <category>
```

### Parameters

- **device:** Device identifier (e.g., Device1)
- **fw:** Firmware version (e.g., fw1)
- **flavor:** Firmware flavor (e.g., enterprise)
- **category:** Package category (e.g., curated)

## Script Breakdown

### Read Environment Variables

```bash
device=$1
fw=$2
flavor=$3
category=$4
```

**Explanation:**

- **device:** The device identifier.
- **fw:** The firmware version.
- **flavor:** The firmware flavor.
- **category:** The package category.

### Define Paths for Packages File and Signature File

```bash
packages_file="./output/${device}/${fw}/${flavor}/${category}/Packages"
sig_file="${packages_file}.sig"
usign_key="${USIGN_PRIVATE_KEY}"
usign_path="./output/usign"
```

**Explanation:**

- **packages_file:** Path to the Packages file that needs to be signed.
- **sig_file:** Path where the signature file (`Packages.sig`) will be created.
- **usign_key:** The Usign private key (provided via an environment variable).
- **usign_path:** Path to the Usign binary.

### Create a Temporary Key File

```bash
temp_usign_key=$(mktemp)
if [ $? -ne 0 ]; then
    echo "Error: Failed to create a temporary file for the Usign key."
    exit 1
fi
echo "$usign_key" > "$temp_usign_key"
```

**Explanation:**

- **Temporary Key File:** Creates a temporary file to store the Usign private key. If the file creation fails, the script exits with an error message.
- **Write Key to File:** Writes the Usign private key to the temporary file.

### Set Permissions for the Temporary Key File

```bash
chmod 600 "$temp_usign_key"
```

**Explanation:**

- **Permissions:** Ensures that the temporary key file has the correct permissions (read and write for the owner only).

### Check if the Packages File Exists

```bash
if [ ! -f "$packages_file" ]; then
    echo "Error: Packages file $packages_file does not exist."
    rm "$temp_usign_key"
    exit 1
fi
```

**Explanation:**

- **Existence Check:** Ensures that the Packages file exists before attempting to sign it. If the file does not exist, the script deletes the temporary key file and exits with an error message.

### Check if the Usign Binary Exists

```bash
if [ ! -f "$usign_path" ]; then
    echo "Error: Usign binary $usign_path does not exist."
    rm "$temp_usign_key"
    exit 1
fi
```

**Explanation:**

- **Existence Check:** Ensures that the Usign binary exists. If the binary does not exist, the script deletes the temporary key file and exits with an error message.

### Sign the Packages File

```bash
$usign_path -S -m "$packages_file" -s "$temp_usign_key" -x "$sig_file"
if [ $? -ne 0 ]; then
    echo "Error: Failed to sign the Packages file"
    rm "$temp_usign_key"
    exit 1
fi
```

**Explanation:**

- **Signing:** Uses the Usign binary to sign the Packages file with the temporary key file, generating a signature file (`Packages.sig`). If the signing process fails, the script deletes the temporary key file and exits with an error message.

### Cleanup

```bash
rm "$temp_usign_key"
```

**Explanation:**

- **Remove Temporary Key File:** Deletes the temporary key file after the signing process is complete.

### Output Success Message

```bash
echo "Packages.sig file generated at $sig_file"
```

**Explanation:**

- **Success Message:** Prints a message indicating the location where the `Packages.sig` file was created.

## Detailed Usage Instructions

### Navigate to the Repository Root

Ensure you are in the root directory of your repository.

```bash
cd /path/to/your/repository
```

### Run the Script

Execute the script with the required parameters.

```bash
./scripts/sign_packages.sh Device1 fw1 enterprise curated
```

### Verify Output

The script will sign the Packages file located in the specified directory (`./output/Device1/fw1/enterprise/curated`) and create a `Packages.sig` file. Check the contents of the directory to ensure the signature file has been generated correctly.

```bash
ls ./output/Device1/fw1/enterprise/curated
```

### Example Run

**Command:**

```bash
./scripts/sign_packages.sh Device1 fw1 enterprise curated
```

**Output:**

```plaintext
Packages file: ./output/Device1/fw1/enterprise/curated/Packages
Signature file: ./output/Device1/fw1/enterprise/curated/Packages.sig
Usign private key: ***
Usign binary: ./output/usign
Signing the Packages file...
Packages.sig file generated at ./output/Device1/fw1/enterprise/curated/Packages.sig
```
```

#### upload_to_s3.md

```markdown
# upload_to_s3.sh

## Description

This script uploads the generated files in the artifacts directory to the specified S3 bucket. It organizes the files based on device, firmware version, flavor, and category, and then uploads them using the AWS CLI.

## Usage

```bash
./scripts/upload_to_s3.sh
```

### Environment Variables

- **AWS_ACCESS_KEY_ID:** AWS Access Key ID.
- **AWS_SECRET_ACCESS_KEY:** AWS Secret Access Key.
- **AWS_REGION:** AWS Region.
- **bucket_name:** S3 bucket name.

## Script Breakdown

### Read Environment Variables

```bash
artifacts_dir="./artifacts"
bucket_name="your-bucket-name"
aws_region="${AWS_REGION}"
aws_access_key_id="${AWS_ACCESS_KEY_ID}"
aws_secret_access_key="${AWS_SECRET_ACCESS_KEY}"
```

**Explanation:**

- **artifacts_dir:** Directory containing the files to be uploaded.
- **bucket_name:** The name of the S3 bucket to which the files will be uploaded.
- **aws_region:** AWS region for the S3 bucket.
-

 **aws_access_key_id:** AWS Access Key ID (provided via an environment variable).
- **aws_secret_access_key:** AWS Secret Access Key (provided via an environment variable).

### Check if the Artifacts Directory Exists

```bash
if [ ! -d "$artifacts_dir" ]; then
    echo "Error: Artifacts directory $artifacts_dir does not exist."
    exit 1
fi
```

**Explanation:**

- **Existence Check:** Ensures that the artifacts directory exists. If the directory does not exist, the script exits with an error message.

### Configure AWS CLI

```bash
aws configure set aws_access_key_id "$aws_access_key_id"
aws configure set aws_secret_access_key "$aws_secret_access_key"
aws configure set region "$aws_region"
```

**Explanation:**

- **Configure AWS CLI:** Sets the AWS CLI configuration using the provided credentials and region.

### Organize and Upload Artifacts to S3

```bash
for artifact in "$artifacts_dir"/*; do
    dest_path="s3://$bucket_name/${artifact##*/}"
    echo "Uploading $artifact to $dest_path"
    aws s3 cp "$artifact" "$dest_path" --recursive --sse AES256
    if [ $? -ne 0 ]; then
        echo "Error: Failed to upload $artifact to $dest_path"
        exit 1
    fi
done
```

**Explanation:**

- **Iterate and Upload:** Iterates through each artifact in the artifacts directory and uploads it to the specified S3 bucket using the AWS CLI.
- **Recursive Upload:** Uses the `--recursive` flag to ensure that directories are uploaded correctly.
- **Server-Side Encryption:** Uses the `--sse AES256` flag to enable server-side encryption with AES-256.

### Output Success Message

```bash
echo "All artifacts uploaded to S3 bucket $bucket_name successfully."
```

**Explanation:**

- **Success Message:** Prints a message indicating that all artifacts have been successfully uploaded to the S3 bucket.

## Detailed Usage Instructions

### Set Environment Variables

Ensure the necessary environment variables are set. This can be done in your CI/CD pipeline or directly in the terminal.

```bash
export AWS_ACCESS_KEY_ID=<your_aws_access_key_id>
export AWS_SECRET_ACCESS_KEY=<your_aws_secret_access_key>
export AWS_REGION=<your_aws_region>
export bucket_name=<your_s3_bucket_name>
```

### Navigate to the Repository Root

Ensure you are in the root directory of your repository.

```bash
cd /path/to/your/repository
```

### Run the Script

Execute the script.

```bash
./scripts/upload_to_s3.sh
```

### Verify Output

The script will upload the contents of the artifacts directory to the specified S3 bucket. You can verify the uploaded files in the AWS S3 Management Console.

### Example Run

**Command:**

```bash
./scripts/upload_to_s3.sh
```

**Output:**

```plaintext
Uploading ./artifacts/somefile.zip to s3://your-bucket-name/somefile.zip
upload: ./artifacts/somefile.zip to s3://your-bucket-name/somefile.zip
All artifacts uploaded to S3 bucket your-bucket-name successfully.
```
```

#### repo_setup.md

```markdown
# repo_setup.sh

## Description

This script sets up the necessary directory structure for the specified device, firmware version, flavor, and category. It then copies the precompiled Usign binary and IPK files into the appropriate directories.

## Usage

```bash
./scripts/repo_setup.sh <device> <fw> <flavor> <category>
```

### Parameters

- **device:** Device identifier (e.g., Device1)
- **fw:** Firmware version (e.g., fw1)
- **flavor:** Firmware flavor (e.g., enterprise)
- **category:** Package category (e.g., curated)

## Script Breakdown

### Read Script Arguments

```bash
device=$1
fw=$2
flavor=$3
category=$4
```

**Explanation:**

- **device:** The device identifier.
- **fw:** The firmware version.
- **flavor:** The firmware flavor.
- **category:** The package category.

### Create Necessary Directories

```bash
mkdir -p ./output/${device}/${fw}/${flavor}/${category}
```

**Explanation:**

- **Directory Creation:** Creates the required directory structure in the output directory based on the provided parameters.

### Copy Precompiled Usign Binary

```bash
cp ./usign/build/usign ./output/usign
echo "Copied usign binary"
```

**Explanation:**

- **Copy Usign Binary:** Copies the precompiled Usign binary from its build location to the output directory.

### Set Execute Permissions for Usign

```bash
chmod +x ./output/usign
echo "Set execute permissions for usign"
```

**Explanation:**

- **Set Permissions:** Sets execute permissions for the Usign binary to ensure it can be executed in subsequent steps.

### Copy Precompiled IPK Files

```bash
echo "Copying IPK files from devices/${device}/${fw}/${flavor}/${category} to ./output/${device}/${fw}/${flavor}/${category}/"
find devices/${device}/${fw}/${flavor}/${category} -type f -name '*.ipk' -exec cp {} ./output/${device}/${fw}/${flavor}/${category}/ \;
echo "IPK files in ./output/${device}/${fw}/${flavor}/${category}/:"
ls -l ./output/${device}/${fw}/${flavor}/${category}/
```

**Explanation:**

- **Copy IPK Files:** Finds and copies all IPK files from the specified source directory to the appropriate output directory.
- **List IPK Files:** Lists the copied IPK files in the output directory for verification.

## Detailed Usage Instructions

### Navigate to the Repository Root

Ensure you are in the root directory of your repository.

```bash
cd /path/to/your/repository
```

### Run the Script

Execute the script with the required parameters.

```bash
./scripts/repo_setup.sh Device1 fw1 enterprise curated
```

### Verify Output

The script will set up the directory structure and copy the necessary files into the specified output directory (`./output/Device1/fw1/enterprise/curated`). Check the contents of this directory to ensure the files have been copied correctly.

```bash
ls ./output/Device1/fw1/enterprise/curated
```

### Example Run

**Command:**

```bash
./scripts/repo_setup.sh Device1 fw1 enterprise curated
```

**Output:**

```plaintext
Copied usign binary
Set execute permissions for usign
Copying IPK files from devices/Device1/fw1/enterprise/curated to ./output/Device1/fw1/enterprise/curated/
IPK files in ./output/Device1/fw1/enterprise/curated/:
total 8
-rw-r--r-- 1 user group 1234 date somepackage.ipk
-rw-r--r-- 1 user group 5678 date anotherpackage.ipk
```
```
