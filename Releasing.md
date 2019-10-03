# Process
We depend on Lerna and CircleCI for our deploy process.
First, we utilize Lerna to update our version number by running `lerna version`.

Then on push of the new tags, CircleCI is configured to run and publish automatically. If it fails, you can run the command locally in order to push the release.

# Latest
```
git checkout master
yarn version:latest
git push --follow-tags
```

# Next
```
git checkout next
yarn version:next
git push --follow-tags
```