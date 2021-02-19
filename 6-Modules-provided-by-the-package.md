# Built-in modules

By default this package already provides you a set of modules ready to use and to be inspected if you want.

They are:

* Memory (data generator) 
* Time (data generator)
* CSV (data consumer)
* ChartJS (data consumer)

You can see that some of them are data generators and others are data consumers. Basically this mans that the module is able to generate data to be logged, or the module is able to consume the data of the log in order to produce something else. You can also have modules that do both, is up to you.

* Example of data generator - the Memory module: The Memory module is a generator because the only thing it does, it to provide information about the memory used to the log mechanism.

* Example of data consumer - the CSV module: The CSV module is a consumer, because all it does is to retrieve the generated information of the log, and format it in a CSV format, and produce an output in such format.

These modules are able to teach you everything you need to know about modules, you just have to dive in the modules, don't be afraid, they are really simple, and with the help of this documentation, doing that will be a piece of cake.

In the next sections, we will analyse each one of them.