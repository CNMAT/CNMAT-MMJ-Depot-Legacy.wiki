MMJ Depot Contribution Guidelines
===

There are two important aspects to the programming style of the CNMAT MMJ Depot.  First, it should be relatively easy for developers to add new patches and second, it should invite users to copy and paste elements into their own patches.  To facilitate these, the number of required elements are minimal.  

Specifically:

* Every patch must assert [authorship](cnmat:node/2994) (if known) and some form of [UC License or Disclaimer](cnmat:node/2994).
* Every "main" patch must have a [help patch](cnmat:node/2995).
* Every patch have the proper [extension](cnmat:node/2992) (eg .pat) and follow the [naming conventions](cnmat:node/2992).
* Every patch or package must have it's own [version number](cnmat:node/2993). 

Another important consideration is avoiding duplication.  Whenever there are two copies of a piece of software, inevitably one ends up changing (like when a bug is fixed), and then the other copy doesn't get updated, so they go out of synch.  (This is called "version skew" and it drives people like Matt and Michael crazy.)  So never have two copies of the same patch in two different places in the Depot; instead move that useful patch into a module or the baseline.  And before you add something new to the Depot, see if you can find something already there that does the same job.

Finally, we are recommending that patches accept control parameters in the form of OSC-style Max messages.  This is especially relevant in Modules -- groovewrap is a good example.
