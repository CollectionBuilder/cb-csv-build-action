# cb-csv-build-action

This repository contains example GitHub Actions workflow files that will successfully build CollectionBuilder projects for hosting on GitHub Pages.
GitHub's suggested [starter Jekyll workflow](https://github.com/actions/starter-workflows/blob/main/pages/jekyll.yml) is very rarely updated and currently triggers a variety of errors and warnings during build. 

## cb-build.yml

The file "cb-build.yml" is a GitHub Action to build CollectionBuilder-CSV projects for hosting on GitHub Pages.
It updates all the sub-action versions and the Ruby version (4.0) used by the starter workflow to avoid errors.
Please ensure your "Gemfile" is up to date with the current [CollectionBuilder-CSV Gemfile](https://github.com/CollectionBuilder/collectionbuilder-csv/blob/main/Gemfile).

To use, copy "cb-build.yml" into the folder ".github/workflows/". 
This is best done directly on the GitHub web interface to avoid possible permissions issues with git push from local.
