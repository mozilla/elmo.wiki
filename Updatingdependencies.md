Updating dependencies in a complex system like elmo is, well, complex. Here's what you should do when you update some external dependencies.

# Mercurial
elmo, master-ball and slave-ball have more or less dependencies on mercurial and its internal python apis. locale-inspector only depends on the command-line interface of mercurial (at this time).

## elmo
Notably, the diff view depends on mercurial. Those are in the pushes app, so you want to run the tests for that.

## master-ball
master-ball depends on the hg server's implementation of the json-pushes api. The use of internal mercurial apis is factored out into the elmo's pushes app.