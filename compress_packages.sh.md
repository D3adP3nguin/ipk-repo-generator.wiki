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