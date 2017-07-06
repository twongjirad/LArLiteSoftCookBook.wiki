# Running the Analysis Chain using the DLLEE Singularity Containers

These instructions are here to guide one through running any of the steps of the DLLEE Analysis Chain using Singularity containers. So far the only system this has been setup on is the Tufts cluster and the Mccaffrey workstation at the Michigan.

These are the following steps

* Supera: convert LArSoft to LArCV/larlite formats
* Tagger
* SSNet
* Vertex
* Tagger Ana Metrics
* Vertex Ana Metrics

The goal is to have a set of events we will use for weekly integration tests. You are also free to use them to see how a change improves the analysis.  We plan to have the following ~1K+ samples available for development

* MC: BNB nue intrinsics with a 10 cm FV cut and a 1e1p final state cut
* MC: BNB mumu events with a 10 cm FV cut, a 10 cm containment for the muon endpoint, and a 1mu1p final state cut
* MC: corsika cosmic only events
* MC: BNB intrinsic nue only (i.e. no cosmics) using the same cuts as the above BNB nue intrinsics sample
* MC: NCpi0 sample
* MC: full BNB cocktail sample
* DATA: EXT-BNB events

## Making a container

### DLLEE Unified container: for tagger, vertex, vertex analysis, tagger analysis stages

### SSNet container: for ssnet stage


## SUPERA

Instructions for this is on the wiki

## TAGGER