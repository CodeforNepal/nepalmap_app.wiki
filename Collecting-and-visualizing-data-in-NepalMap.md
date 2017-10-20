There are several steps to adding a data set. We welcome a contribution that accomplishes any or all of that work. If the data is in PDF form, the first steps would be:

- extracting data from a PDF into a CSV
- converting data into a format (typically CSV) that can be used to populate a table

It is possible to do these steps as one.

If the data is already in a CSV, it will need transforming into a shape that can be used in NepalMap.

Using census data for religion as an example, the format for the data would look something like:

```
geo_code, geo_level, religion, sex, total
01,district,Hindu,male,21957
01,district,Hindu,female,23801
01,district,Buddhist,male,12308
01,district,Buddhist,female,13846
01,district,Islam,male,1
01,district,Islam,female,1
01,district,Kirati,male,24064
01,district,Kirati,female,27764
...
```
(The data for this is example is in Table 8 [here](https://github.com/opennepal/datasources/blob/Population/Census/Volume05Part01.pdf), starting on page 278.)

The mappings from district name to `geo_code` can be found [here](https://github.com/Code4Nepal/maptools/blob/master/shared/geoidmappings.py). ("01" is the code for Taplejung.) The maptools project also has samples of scripts that have been used to transform data.

If there is no national total in the data set we also need to sum up all the district entries to get national totals.

After data conversion here are the steps we take to get the data into www.nepalmap.org

- write an SQL file that creates the table. See, for example, [the SQL files in the project](https://github.com/Code4Nepal/nepalmap_app/tree/dev/sql)
- link that table up with the Wazimap framework via [tables.py](https://github.com/Code4Nepal/nepalmap_app/blob/dev/wazimap_np/tables.py)
- decide how to display the data, like, for example, our [presentation of language](https://www.nepalmap.org/profiles/country-NP-nepal/#language) or [literacy rates by gender](https://www.nepalmap.org/profiles/country-NP-nepal/#literacy-by-sex)
- collect the data in the way we want to display it in the profiles section of the project, like [this for demographic data](https://github.com/Code4Nepal/nepalmap_app/blob/dev/wazimap_np/demographics.py)
- Update the HTML templates for rendering the data, like [this for demographic data](https://github.com/Code4Nepal/nepalmap_app/blob/dev/wazimap_np/templates/profile/sections/demographics.html)
