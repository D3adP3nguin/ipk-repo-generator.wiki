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
    > "$manifest_file" # Empty the file before appending new data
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