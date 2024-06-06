Description:

This script generates a list of directory paths that match the pattern devices/*/*/*/*. The generated paths are printed with the necessary indentation so that they can be directly copied and pasted into the matrix section of a GitHub Actions YAML file.
 Usage: ./scripts/generate_matrix_paths.sh


Script Breakdown
Output the Current Directory
 echo "Current directory: $(pwd)"
Explanation:
Current Directory: Prints the current working directory for debugging purposes.


List Directories
 paths=$(ls -d devices/*/*/*/* 2>/dev/null)
Explanation:
List Directories: Uses the ls -d command to list directories that match the devices/*/*/*/* pattern. Any errors (e.g., if no directories match the pattern) are redirected to /dev/null to suppress them.


Output the Generated Paths
 echo "Generated paths:"
 echo "$paths" | while read -r path; do
     echo "          - ${path}"
 done
Explanation:
Print Paths: Prints each path with the necessary