MMJ Depot Contribution Guidelines
===

If you would like to contribute a MAX/MSP/Jitter/GEN~/.js patch for eventual inclusion in the MMJ-Depot 2, simply mail your patch/abstraction or application along with a help file to <admin@cnmat.berkeley.edu>.  The patch will be reviewed and aligned for the Depot by someone at CNMAT (eventually, and be patient), and you will be credited as the author.  Note that the patch will then fall under the license of the University of California (see authorship https://github.com/CNMAT/CNMAT-MMJ-Depot/wiki/Authorship).  This license has no serious implication for a contributor and simply indemnifies the University of California from liability for any use.  

++++


Basic practice and protocol for DEPOT patches are as follows:

* Every help patch must assert [authorship](https://github.com/CNMAT/CNMAT-MMJ-Depot/wiki/Authorship) (if known) and some form of UC License or Disclaimer.
* Every "main" patch must have a [help patch](https://github.com/CNMAT/CNMAT-MMJ-Depot/wiki/Help-Patches).
* Every patch have the proper extension (eg .maxpat, .maxhelp) and follow the [naming conventions](https://github.com/CNMAT/CNMAT-MMJ-Depot/wiki/Naming-Conventions).
* Every patch or package must have it's own [version number](https://github.com/CNMAT/CNMAT-MMJ-Depot/wiki/Version-Numbers). 
* There are two patches in the depot that allow contributers to submit their own patches and have them show up in the dynamically created overview.  These are "banner.maxpat" and "badge.maxpat".  Both are covered below.

Note on Duplication: 

Another important consideration is avoiding duplication.  Whenever there are two copies of a piece of software, inevitably one ends up changing (like when a bug is fixed), and then the other copy doesn't get updated, so they go out of synch.  So never have two copies of the same patch in two different places in the Depot; instead move that useful patch into a module or the baseline.  And before you add something new to the Depot, see if you can find something already there that does the same job.


Please find more details on including your patch into our system [here](https://github.com/CNMAT/CNMAT-MMJ-Depot/wiki/Authorship).