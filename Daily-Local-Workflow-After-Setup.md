1. Make changes and commit locally to master branch
1. Test all changes and ensure no bugs have been introduced
1. Validate `readme.txt` with https://wordpress.org/plugins/about/validator/
1. Run `git svn dcommit` to push changes to WordPress.org SVN repo
1. Tag any releases as needed `git tag -a vx.x <commit hash>`
1. `git push -f origin master` to update GitHub repo
