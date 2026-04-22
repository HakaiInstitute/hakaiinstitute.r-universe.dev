# HakaiInstitute setup for the r-universe

This repository holds a `packages.json` files
with the packages to be included in the dedicated universe 
[HakaiInstitute.r-universe.dev/](https://HakaiInstitute.r-universe.dev)


HakaiInstitute r-universe project: <https://github.com/orgs/HakaiInstitute/projects>

Source universe for HakaiInstitute: <https://github.com/r-universe/HakaiInstitute>

Last deployment: <https://HakaiInstitute.r-universe.dev>

## Adding a new package to the r-universe

Just commit to [packages.json](https://github.com/HakaiInstitute/universe/blob/master/packages.json) with the following information:

```json

[
  ...
  },

  {
    "package": "name_of_the_package",
    "url": "https://url_of_the_repo",
    "branch" : "optional: name_of_the_branch e.g main",
    "subdir": "optional: name_of_the_subdir"
  },
  
  ...
  
  {
    "package": "pkg",
    "url": "https://github.com/HakaiInstitute/pkg"
  }
]
```

In a few minutes it would be available on 
<https://HakaiInstitute.r-universe.dev>.  

## Usage

```r

# Enable this universe
options(repos = c(
    HakaiInstitute = 'https://HakaiInstitute.r-universe.dev',
    CRAN = 'https://cloud.r-project.org'))

# Install some packages
install.packages('eurostat')

```
