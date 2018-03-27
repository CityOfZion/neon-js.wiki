## Release

neon-js revolves around a weekly minor release cycle with a quarterly major release. 

### Major 

Major releases are planned in advanced as they introduce breaking changes and large features that might involve a lot more work than a week. A major release will be introduced with each quarter, with each quarter starting on the 1st of that month and ending on the last day of the 3rd month. Thus, the quarters are as follows:

1. 1st JAN to 31st MAR
2. 1st APR to 30th JUN
3. 1st JUL to 10th SEP
4. 1st OCT to 31st DEC

The exact timezone is not fixed but rather follows the maintainer's timezone. Currently, it is PST(California).

The maintainer may choose to support the previous major release with bugfix patches but there are no plans for supporting previous major releases with feature upgrades.

### Minor

Minor releases are done periodically to introduce new features developing on `dev` onto `master`. These are usually done on a weekly basis and are likely to occur on Mondays (PST). If there are no new features on `dev`, non-urgent bug fixes are released as a patch instead. It is possible that there is nothing new and no release will be done that week.

### Patch

Patches are usually worked and merged directly into master, then released as soon as possible. There is no schedule for high priority fixes but there are occasions where bugs can be fixed but await release in `dev`. These include typings bugs (which can be overridden by `any`) or test bugs. These bugs will be fixed by the Monday release.