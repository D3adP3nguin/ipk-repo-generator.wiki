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