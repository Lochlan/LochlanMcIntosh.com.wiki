When spinning up a new server it's necessary to log in and manually install python requirements with `pip install -r $OPENSHIFT_REPO_DIR/requirements.txt`

Currently this part of the build fails without this manual step, but it seems to be only necessary the first time .