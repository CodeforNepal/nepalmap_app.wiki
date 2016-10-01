Wazimap has templates for designing tables. The [directions](http://wazimap.readthedocs.io/en/latest/data.html#configuring-tables) in Wazimap's documentation are useful.

Some examples of how this is done can be found in the [Wazimap Kenya](https://github.com/CodeForAfrica/Wazimap.Kenya) project.

This is a brief description of applying this approach to the Nepal Map data. There is room for improvement. Notably, generating the SQL file for populating data as described below is labor intensive. There may be better ways.

# Defining a table
Tables are defined in the `tables.py` file.
A `FieldTable` is declared by providing it with an array of variables. Other params can also be declared. Based on examples from other Wazimap implementations, the most commonly used params seem to be `universe` and `table_per_level`. `universe` would be something like "Population" or "People aged 5 years and older" or "Households". `table_per_level` is a signal whether or not this data set has a separate table for each geographic level, like "country" or "district".

## Defining a field table with a single variable

The cooking fuel data set is an example of a table with one variable. We declare that variable, "main type of cooking fuel", in the field table declaration.

```
FieldTable(['main type of cooking fuel'], universe='Households',`
           `table_per_level=False)
```

Here the only variable is the type cooking fuel. It is data at the household level, and we will store data for all levels -- country and district (and others if we expand to VDCs or other geographic levels) -- in one table. The table that will be created looks like this:

```
CREATE TABLE maintypeofcookingfuel (
    geo_level character varying(15) NOT NULL,
    geo_code character varying(10) NOT NULL,
    "main type of cooking fuel" character varying(128) NOT NULL,
    total integer NOT NULL
);
```

Please note you do not have to write a `CREATE TABLE` statement. The table will be created automatically via a migration. See [below](https://github.com/Code4Nepal/nepalmap_app/wiki/Designing-and-Populating-Tables#creating-the-table-in-postgresql).

## Defining a field table with more than one variable

Education level passed by sex is an example of a data set with two variables. We declare both "education level passed" and "sex" as variables in the field table declaration:

```
FieldTable(['education level passed', 'sex'],
           universe='People aged 5 years and older', table_per_level=False)
```

Here we are declaring a table that will report education level by sex for people who are at least five years old and, as with the cooking fuel example, we will store data for all levels in one table. The table that will be created looks like this:
```
CREATE TABLE educationlevelpassed_sex (
    geo_level character varying(15) NOT NULL,
    geo_code character varying(10) NOT NULL,
    "education level passed" character varying(128) NOT NULL,
    sex character varying(128) NOT NULL,
    total integer NOT NULL
);
```

Again, please note you do not have to write a `CREATE TABLE` statement. The table will be created automatically via a migration. See [below](https://github.com/Code4Nepal/nepalmap_app/wiki/Designing-and-Populating-Tables#creating-the-table-in-postgresql).

# Creating the table in PostgreSQL

Table creation is done through Django migrations. Once a table has been declared in `tables.py`, a migration can be run to generate the table.

Run `python manage.py migrate`. Log into Postgres, and you will see that the table has been created.

# Generating, editing and using SQL files to populate tables.

The other Wazimap projects have an `sql` directory which holds SQL for populating tables. This example is being followed in Nepal Map. What has been done so far is to run `pg_dump` to create a file and edit the file so that it will be able to be used to drop, create and populate tables fresh.

## Generating an SQL file for a table

Run pg_dump to create a file for use. This assumes that migrations have been run and the table exists. Here is a sample for education level by sex:

```
pg_dump -U wazimap_np wazimap_np -t educationlevelpassed_sex > sql/educationlevelpassed.sql
```

## Editing the file

There are two things that need to be done when editing the file.

### Adding `ALTER` statements to drop constraints and drop the table before creation.
Here is an example for cooking fuel.

```
ALTER TABLE IF EXISTS ONLY public.maintypeofcookingfuel DROP CONSTRAINT IF EXISTS maintypeofcookingfuel_pkey;
DROP TABLE IF EXISTS public.maintypeofcookingfuel;
```

See [here](https://github.com/Code4Nepal/nepalmap_app/blob/master/sql/cookingfuel.sql#L15)

### Inserting data
The file created with `pg_dump` has a `COPY` statement in it. If there is no data in your database, that will be empty, like this:

```
COPY educationlevelpassed_sex (geo_level, geo_code, "education level passed", sex, total) FROM stdin;
\.
```

Data can be added to `COPY` statement, with one line of text equaling one row of data. Set the order of the fields in the copy statement to match the order of the fields in your data. `FROM stdin` expects tabs by default. You can specify a different delimiter if you wish. If for example, the data is comma-separated, you can add ` WITH DELIMITER ','`  to the copy statement. See [here](https://github.com/Code4Nepal/nepalmap_app/blob/master/sql/cookingfuel.sql#L42) for an example.

# Populating tables

You can `cat` the SQL files and pipe them to PostgreSQL, like this:

```
cat sql/*.sql | psql -U wazimap_np -W wazimap_np
```