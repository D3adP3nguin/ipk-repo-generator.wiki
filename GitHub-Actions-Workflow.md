The workflow is defined in generate_repo.yaml and performs the following steps:


## 1. Checkout Repository
Step:
`- name: Checkout repository`
  `uses: actions/checkout@v4`
Description:
Checks out the repository so that the workflow has access to the code and files in the repository. This is the first step in the workflow to ensure that all subsequent steps can access the necessary files.


## 2. Get Names
Step:
`- name: Get names`
  `id: name`
  `run: |`
    `device=$(echo ${{ matrix.path }} | cut -d/ -f2)`
    `fw=$(echo ${{ matrix.path }} | cut -d/ -f3)`
    `flavor=$(echo ${{ matrix.path }} | cut -d/ -f4)`
    `category=$(echo ${{ matrix.path }} | cut -d/ -f5)`
    `date=$(date +'%Y-%m-%d')`

    `echo "device=$device"`
    `echo "fw=$fw"`
    `echo "flavor=$flavor"`
    `echo "category=$category"`
    `echo "date=$date"`

    `echo "device=${device}" >> $GITHUB_ENV`
    `echo "fw=${fw}" >> $GITHUB_ENV`
    `echo "flavor=${flavor}" >> $GITHUB_ENV`
    `echo "category=${category}" >> $GITHUB_ENV`
    `echo "date=${date}" >> $GITHUB_ENV`
Description:
Extracts device, firmware version, flavor, and category from the matrix path. These values are then stored in environment variables for use in subsequent steps.


## 3. Install Dependencies
Step:
`- name: Install dependencies`
`  run: |`
    `sudo apt-get update`
    `sudo apt-get install -y gzip tar coreutils zip awscli`
Description:
Installs the necessary dependencies required for the scripts to run. This includes tools like gzip, tar, coreutils, zip, and awscli.


## 4. Create Necessary Directories
Step:
`- name: Create necessary directories`
  `run: |`
    `mkdir -p ./output/${{ env.device }}/${{ env.fw }}/${{ env.flavor }}/${{ env.category }}`
Description:
Creates the required directory structure in the output directory based on the device, firmware version, flavor, and category.

## 5. Copy Precompiled Usign Binary
Step:
`- name: Copy precompiled usign binary`
  `run: |`
    `cp ./usign/build/usign ./output/usign`
    `echo "Copied usign binary"`
Description:
Copies the precompiled Usign binary to the output directory. Usign is a utility for OpenWRT package signing.


## 6. Set Execute Permissions for Usign
Step:
`- name: Set execute permissions for usign`
  `run: |`
    `chmod +x ./output/usign`
    `echo "Set execute permissions for usign"`
Description:
Sets the execute permissions for the Usign binary to ensure it can be run in subsequent steps.


## 7. Copy Precompiled IPKs
Step:
`- name: Copy precompiled IPKs`
  `run: |`
    `echo "Copying IPK files from ${{ matrix.path }} to ./output/${{ env.device }}/${{ env.fw }}/${{ env.flavor }}/${{ env.category }}/"`
    `find ${{ matrix.path }} -type f -name '*.ipk' -exec cp {} ./output/${{ env.device }}/${{ env.fw }}/${{ env.flavor }}/${{ env.category }}/ \;`
    `echo "IPK files in ./output/${{ env.device }}/${{ env.fw }}/${{ env.flavor }}/${{ env.category }}/:"`
    `ls -l ./output/${{ env.device }}/${{ env.fw }}/${{ env.flavor }}/${{ env.category }}/`
Description:
Copies the precompiled IPK files from the source directory to the appropriate output directory.

## 8. Generate Packages File
Step:
`- name: Generate Packages file`
  `run: |`
    `chmod +x ./scripts/generate_packages.sh`
    `./scripts/generate_packages.sh ${{ env.device }} ${{ env.fw }} ${{ env.flavor }} ${{ env.category }}`
    `echo "Contents of Packages file:"`
    `cat ./output/${{ env.device }}/${{ env.fw }}/${{ env.flavor }}/${{ env.category }}/Packages`
Description:
Runs the generate_packages.sh script to create the Packages file, which contains metadata about the IPK files.


## 9. Compress Packages File
Step:
`- name: Compress Packages file`
  `run: |`
    `chmod +x ./scripts/compress_packages.sh`
    `./scripts/compress_packages.sh ${{ env.device }} ${{ env.fw }} ${{ env.flavor }} ${{ env.category }}`
Description:
Runs the compress_packages.sh script to create Packages.gz by compressing the Packages file.


## 10. Generate Packages Manifest
Step:
`- name: Generate Packages manifest`
  `run: |`
    `chmod +x ./scripts/generate_manifest.sh`
    `./scripts/generate_manifest.sh ${{ env.device }} ${{ env.fw }} ${{ env.flavor }} ${{ env.category }}`
    `echo "Contents of Packages.manifest file:"`
    `cat ./output/${{ env.device }}/${{ env.fw }}/${{ env.flavor }}/${{ env.category }}/Packages.manifest`
Description:
Runs the generate_manifest.sh script to create the Packages.manifest file, which lists all files in the IPK packages.


## 11. Sign Packages File
Step:
`- name: Sign Packages file`
  `env:`
    `USIGN_PRIVATE_KEY: ${{ secrets.USIGN_PRIVATE_KEY }}`
  `run: |`
    `chmod +x ./scripts/sign_packages.sh`
    `./scripts/sign_packages.sh ${{ env.device }} ${{ env.fw }} ${{ env.flavor }} ${{ env.category }}`
Description:
Runs the sign_packages.sh script to sign the Packages file using the Usign private key.


## 12. Prepare Files for Zipping
Step:
`- name: Prepare files for zipping`
  `run: |`
    `mkdir -p ./to_zip/${{ env.device }}/${{ env.fw }}/${{ env.flavor }}/${{ env.category }}`
    `cp -r ./output/${{ env.device }}/${{ env.fw }}/${{ env.flavor }}/${{ env.category }}/* ./to_zip/${{ env.device }}/${{ env.fw }}/${{ env.flavor }}/${{ env.category }}`
Description:
Prepares the files for zipping by copying them to the to_zip directory.


## 13. Zip Files
Step:
`- name: Zip files`
  `run: |`
    `cd ./to_zip`
    `zip -r ../${{ env.device }}-${{ env.fw }}-${{ env.flavor }}-${{ env.category }}-${{ env.date }}.zip *`
    `cd ..`
Description:
Creates a ZIP file of the prepared files for each combination of device, firmware version, flavor, and category.


## 14. Upload Individual Artifacts
Step:
`- name: Upload individual artifacts`
  `uses: actions/upload-artifact@v4`
  `with:`
    `name: ${{ env.device }}-${{ env.fw }}-${{ env.flavor }}-${{ env.category }}-${{ env.date }}`
    `path: ./${{ env.device }}-${{ env.fw }}-${{ env.flavor }}-${{ env.category }}-${{ env.date }}.zip`
    `if-no-files-found: warn`
    `compression-level: 6`
    `overwrite: false`
Description:
Uploads the ZIP files as GitHub Actions artifacts.


## 15. Download All Artifacts
Step:
`- name: Download all artifacts`
  `uses: actions/download-artifact@v4`
  `with:`
    `path: ./artifacts`
Description:
Downloads all artifacts from the previous job to the artifacts directory.


## 16. Organize and Upload to S3
Step:
`- name: Organize and upload to S3`
  `env:`
    `AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}`
    `AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}`
    `AWS_REGION: ${{ secrets.AWS_REGION }}`
  `run: |`
    `mkdir -p master`
    `for file in $(find ./artifacts -type f -name '*.zip'); do`
      `base_name=$(basename $file)`
      `device=$(echo $base_name | cut -d- -f1)`
      `fw=$(echo $base_name | cut -d- -f2 | sed 's/fw_//')`
      `flavor=$(echo $base_name | cut -d- -f3)`
      `category=$(echo $base_name | cut -d- -f4)`
      `date=$(echo $base_name | cut -d- -f5 | sed 's/\.zip//')`
      `new_path="master/$device/fw_$fw/$flavor/$category"`
      `mkdir -p $new_path`
      `unzip -j -d $new_path $file`
    `done`
    `aws s3 sync master s3://wrtrepo-out-test`
Description:
Organizes the files and uploads them to the specified S3 bucket.


## 17. Create Master ZIP File
Step:
`- name: Create master ZIP file`
  `run: |`
    `mkdir -p master_repo`
    `cp -r master/* master_repo/`
    `zip -r master_repo.zip master_repo`
    `echo "Contents of master_repo:"`
    `ls -R master_repo`
Description:
Creates a master ZIP file of the organized files in the master_repo directory.


## 18. Upload Master ZIP File
Step:
`- name: Upload master ZIP file`
  `uses: actions/upload-artifact@v4`
  `with:`
    `name: master_repo`
    `path: master_repo.zip`
Description:
Uploads the master ZIP file as a GitHub Actions artifact.