Once you've run Geneshot, you will want to look at the results. Because Geneshot runs many different types of analyses, you may have to consult this documentation in order to find the element of the results which is most important for your application.

All of the individual aspects of the results can be found in two formats:

  - A compressed text file in the output directory
  - A table in the `results.hdf5` file written to the output directory

NOTE: The file format [HDF5](https://support.hdfgroup.org/HDF5/whatishdf5.html) is used to collect all of the results because of its flexible support for combining multiple tabular datasets into a single data object. We have found that the most convenient way to read and write this data format is with the [Python/Pandas library](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.read_hdf.html#pandas.read_hdf).