Notes on how to do this

* First, create a Supera process module. Use one of the existing ones as a template -- but, basically, one is gathering truth larsoft data products and passing it to a function to create your ground truth labels
* The Supera header also includes lines to create a factory instance for your module, so that the maanger module, `LArSoftSuperaSriver` can call it up and run it
* The `LArSoftSuperaSriver` is configured using a supera fcl file, which allows you to run a series of supera modules.  The modules can reference the produces of upstream supera models in case that is helpful in generatingn your ground truth.

* after your write your module, you need to setup the fcl files to run it
* to do so using a template soluation, add a configuration for it in dlprod_fclbase_analyzer.fcl by creating a copy of SuperaWholeView and then set the configuration super fcl.
* add the configuration to the set of dl analyzers: `dlprod_analyzers`
* then you can call this analyzer in your driver fcl file
* tutorial slides are needed here I think.