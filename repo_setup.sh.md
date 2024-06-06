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