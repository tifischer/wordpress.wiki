Manually removed a zip file with a space in the name.  Then committed the change and tried to push the changes but, the push failed.  When trying to remove the file using git filter-branch I received a syntax error because of the space.  The error was the same regardless of the backslash.

Tried: 
TiffanychersMBP:wordpress admin$ git filter-branch -f --tree-filter 'rm -f ./wp-content/plugins/codecanyon-2751380-slider-revolution-responsive-wordpress-plugin\ (1).zip' HEAD
Rewrite c31065a01f54a87ba2d08495d1a674f763d19cb4 (1/3)/Library/Developer/CommandLineTools/usr/libexec/git-core/git-filter-branch: eval: line 318: syntax error near unexpected token `('
/Library/Developer/CommandLineTools/usr/libexec/git-core/git-filter-branch: eval: line 318: `rm -f ./wp-content/plugins/codecanyon-2751380-slider-revolution-responsive-wordpress-plugin\ (1).zip'
tree filter failed: rm -f ./wp-content/plugins/codecanyon-2751380-slider-revolution-responsive-wordpress-plugin\ (1).zip

Tried ignoring the file did not help

Escaped space and parenthesis, this worked finally:
git filter-branch -f --tree-filter 'rm -f ./wp-content/plugins/codecanyon-2751380-slider-revolution-responsive-wordpress-plugin\ \(1\).zip'