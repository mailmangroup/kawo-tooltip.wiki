Steps required to create a new release of `kawo-tooltip`:

1. Update version number on line 4 of `kawo-tooltip.js`
2. Update version number on line 3 of `bower.json`
3. Update version number badge on line 3 of `README.md`
4. Run uglify to create `dist/kawo-tooltip.min.js`
5. Commit changes
6. Create new version tag `git tag -a v1.0.x -m 'Reason for new version'`
7. Push tag to GitHub `git push origin v1.0.x`
8. Visit project to check successful: https://github.com/mailmangroup/kawo-tooltip/releases
9. Update jsfiddle to use latest dist version: http://jsfiddle.net/alexduncan/ce296hyo/