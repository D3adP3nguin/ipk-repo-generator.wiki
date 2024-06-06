Workflow
The workflow is defined in the generate_repo.yaml file and is triggered on push events for .ipk files or manually via the
workflow_dispatch event.
Scripts:
1. generate_packages.sh
2. compress_packages.sh
3. generate_manifest.sh
4. sign_packages.sh
5. upload_to_s3.sh
6. repo_setup.sh (initial setup script, if needed)
Connect your Github account
Usage
To trigger the workflow, push .ipk files to the repository or manually dispatch the workflow via the GitHub Actions interface.