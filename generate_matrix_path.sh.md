## Description

This script generates a list of directory paths that match the pattern `devices/*/*/*/*`. The generated paths are printed with the necessary indentation so that they can be directly copied and pasted into the matrix section of a GitHub Actions YAML file.

## Usage

```bash
./scripts/generate_matrix_paths.sh
```



## Script Breakdown

### Output the Current Directory

``` bash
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
```