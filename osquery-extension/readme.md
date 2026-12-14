Recipe for macadmins osquery-extension - https://github.com/macadmins/osquery-extension

## Notes:

This recipe will download from the latest release (v1.x) from GitHub https://github.com/macadmins/osquery-extension.

It will copy the Darwin binary and create a pkg to deploy to the updated Osquery path `/opt/osquery-extensions/macadmins_extension.ext`.

The package only installs the binary. It does not load it: add the path to the `extensions.load` file of your osquery deployment, and restart `osqueryd`.

The download is checked against the code signature of the Mac Admins Open Source team (`T4SK8ZXCXG`).
