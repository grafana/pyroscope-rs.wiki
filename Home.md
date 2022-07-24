Welcome to the pyroscope-rs wiki!

These are unorganized notes to be saved for later to be triaged into an actual wiki.

### Making a release

To make a release, first manually bump the version of the package you want to release, create a tag and then push the tag.

e.g.: To make a new `lib` release, update `Cargo.toml` version; create a new tag `git tag -a lib-0.x.y -m "lib 0.x.y" and then `git push origin --tag`

Possible releases

- **lib**: `git tag -a lib-x.y.z -m "lib x.y.z"`
- **cli**: `git tag -a cli-x.y.z -m "cli x.y.z"`

Backends:

- **Rust**: `git tag -a pprofrs-x.y.z -m "pprofrs x.y.z"`
- **Ruby**: `git tag -a rbspy-x.y.z -m "rbspy x.y.z"`
- **Python**: `git tag -a pyspy-x.y.z -m "pyspy x.y.z"`

Packages:

- **Ruby**: `git tag -a ruby-x.y.z -m "ruby x.y.z"`
- **Python**: `git tag -a python-x.y.z -m "python x.y.z"`

### Publishing a release

Once a tag is pushed, a draft release is published. Publishing the draft release should trigger the action that will push the packages to the relevant cloud package manager.
