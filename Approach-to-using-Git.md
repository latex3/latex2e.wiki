# The team approach

The approach used by the team in the LaTeX2e repository is essentially [Gitflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow), although this arises primarily as it works for us rather than for any sense of picking a formal workflow. In particular, the need t create pre-releases means that we use two major branches: `master` and `develop`.

#  The `master` branch

The `master` branch is the _current release_ state of LaTeX2e. As such, changes here have to be carefully tested, and major releases are accompanied by a matching _LaTeX News_. Urgent changes to the kernel or required packages may be made using hotfix branches, which are typically named as `hotfix/gh<issue>` or `hotfix/<problem>`.

Hotfixes like that are branched off from master and then later merged to `master` for distrib to CTAN and to `develop` for keeping that in sync for further development.

# The `develop` branch

This is the main development branch and is use to create pre-releases which can be sent to CTAN (and thus TeX Live/MiKTeX) for testing 'in the wild'. In contrast to 'pure' Gitflow, we are happy for _small_ changes to be added directly to `develop`. Larger feature development should take place in feature branches off `develop`; naming is flexible, usually a one-word description or when fixing an issue usually `gh<number>`.