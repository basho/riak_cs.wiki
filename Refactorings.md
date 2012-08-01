# Refactoring Ideas

This is an informal page at the moment, just a list of things that
can be improved.

## Major reorganization

There is a currently some copy-paste-edit code shared between Riak CS and Stanchion. This is
starting to become a maintenance nightmare. I (Reid) have tried three approaches to (quickly) rectify this,
but it's become clear that it is not a trivial task. I think creating a separate [Riak CS Core](https://github.com/basho/riak-cs-core) repo is the way to go, but there is not yet a clear list of modules that should go there. The basic (though still evolving) idea of the code breakdown might be something like this: