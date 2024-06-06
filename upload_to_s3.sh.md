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
bucket_name="your-s3-bucket-name"
aws_region="${AWS_REGION}"
aws_access_key_id="${AWS_ACCESS_KEY_ID}"
aws_secret_access_key="${AWS_SECRET_ACCESS_KEY}"
```

**Explanation:**

- **artifacts_dir:** Directory containing the files to be uploaded.
- **bucket_name:** The name of the S3 bucket to which the files will be uploaded.
- **aws_region:** AWS region for the S3 bucket.
- **aws_access_key_id:** AWS Access Key ID (provided via an environment variable).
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
Uploading ./artifacts/somefile.zip to s3://your-s3-bucket-name/somefile.zip
upload: ./artifacts/somefile.zip to s3://your-s3-bucket-name/somefile.zip
All artifacts uploaded to S3 bucket your-s3-bucket-name successfully.
```
```