Removing large files problem.  Zip files were too large to push so I manually deleted the files, committed the changes and then attempted to push.  However, GitHub does not recognize the files as being deleted so I receive the same errors.  Tried installing BFG: https://rtyley.github.io/bfg-repo-cleaner/ to remove the ZIP files from your history.  However, this software may not be compatible with all Mac products because I could not get it installed. 

Tried:
> git filter-branch --tree-filter 'rm -f ./wp-content/uploads.zip' HEAD
worked!
