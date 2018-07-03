# Writing an Annotator

This section provides a tutorial-style description of writing an annotator from start to finish. For detailed documentation on each component of an annotator, try [Annotator Reference](./Annotator-Reference)

## Locating The Modules Directory

To begin writing a new annotator, the user should first locate their modules directory. Cravat offers `cravat-admin md` to quickly view the current modules directory.

```bash
$ cravat-admin md
/Python36/lib/site-packages/cravat/modules
```

By default, the modules directory will be found in the user's Python installation directory at `Python36/lib/site-packages/cravat/modules`. However, users can also change their modules directory by passing the new directory as an argument to `cravat-admin md`.

```bash
$ cravat-admin md /my/custom/modules/location
/my/custom/modules/location
$ cravat-admin md
/my/custom/modules/location
```

The modules directory is where all cravat modules will be found. Modules are split into sub-directories by type. Annotator modules will be found in the sub-directory `annotators`. This is where a user will create their own cravat annotator.

## Starting from the Template

Cravat offers the command-line utility `new-annotator` to easily create an annotator from a template. For example, a user writing a new annotator named `example_annotator` would begin with:

```bash
$ cravat-admin new-annotator example_annotator
annotator example_annotator created at /Python36/Lib/site-packages/cravat/modules/annotators/example_annotator
```

This will create the following template file structure for an annotator:

```text
example_annotator/
    |───example_annotator.md
    |───example_annotator.yml
    |───example_annotator.py
    └───data/
        └───annotator_template.sqlite
```

In this tutorial, a basic annotator will be constructed from the `new-annotator` template. For each variant, this annotator will have (trivial) three outputs.

1. The variant's genomic position along the chromosome as in the range [0,1], where 0 is the first position of the chromosome, and 1 is the last.
2. The reference bases, with nucleotide abbreviations expanded to full names such that `ATG` becomes `AdenineThymineGuanine` .
3. The number of bases in the reference.

 The final files can be found at [example_annotator](https://github.com/KarchinLab/OpenCRAVATPublic/tree/master/maintenance/example_annotator).

## Establishing Inputs and Outputs
Before adding data and code to the `example_annotator`, it is helpful to preemptively establish what the input and output will be.

### Input
The input for `example_annotator` (and likewise for all annotator modules) will be a CRAVAT input file. A CRAVAT input file is a tab separated text file that describes a variant by the following sequential columns: Id, Chromosome, Position, Strand, Reference-Base, Alternate-Base, and Sample. More information on CRAVAT input files can be found at [File Formats: Input File](./File-Formats#input-files).

Below is a couple line snippet of `input.txt`, the CRAVAT input file used in this tutorial:

```
var001	chr2	112501307	+	C	A	
var002	chr14	104770363	+	T	A	s1  tag_val1,tag_val2
var003	chrX	71127984	+	A	G	s2
var004	chr14	91974629	+	T	G	s3
var005	chr12	57094662	+	G	T	s4 tag_val
...
```
### Output
The output for `example_annotator` will also be a tab separated text file. However, the columns will depend on the contents of `example_annotator.py` and `example_annotator.yml`. The subsequent sections describe adding code and data to achieve the functionality described in [Starting from the Template](#starting-from-the-template); however, as a preliminary exercise, `cravat` can be executed with the un-edited template files:

```bash
$ cravat input.txt -a example_annotator
```

The output will be the file `input.txt.example_annotator.var`, located in the directory of `input.txt`. However, since the unedited template code effectively does nothing, the output will be as follows:

```
#name=example_annotator
#displayname=Annotator Template
#column=0,UID,uid,int
#column=1,Placeholder Annotation,placeholder_annotation,string
#no_aggregate=
#UID	Placeholder Annotation
1	placeholder value
2	placeholder value
3	placeholder value
4	placeholder value
5	placeholder value
```

After following the instructions of the subsequent sections, `example_annotator` can be re-run and will produce the following `input.txt.example_annotator.var` output:

```
#name=example_annotator
#displayname=Example
#column=0,UID,uid,int
#column=1,Chrom start fraction,start_fraction,float
#column=2,Full nucleotide reference,verbose_ref,string
#column=3,Reference length,ref_len,int
#no_aggregate=
#UID	Chrom start fraction	Full nucleotide reference	Reference length
1	0.46450996219638885	Cytosine	1
2	0.9787623688482121	Thymine	1
3	0.45582912094935113	Adenine	1
4	0.8592249103305624	Thymine	1
5	0.4283963956144345	Guanine	1
```


## Adding the Data

To begin writing an annotator, a developer will need to provide the annotator's data files. These files will be placed in the data subdirectory. `example_annotator` will use a single sqlite file as its data source. It is available [here](https://github.com/KarchinLab/OpenCRAVATPublic/tree/master/maintenance/example_annotator/data/example_annotator.sqlite).

The database includes a two tables, `chrom_length`, and `nucleotide_names`. `chrom_length` holds the number of nucleotides in each chromosome. The schema for `chrom_length` is:

```sql
CREATE TABLE 'chrom_length' (
    'chrom' TEXT NOT NULL UNIQUE,
    'len' INTEGER NOT NULL,
    PRIMARY KEY('chrom')
)
```

The data in the `chrom_length` is as follows, in tsv form.

```tsv
#chrom  len
1   248956422
2   242193529
3   198295559

...

X   156040895
Y   57227415
```

The second table, `nucleotide_names`, contains the data used to map nucleotide abbreviations to their full names. The schema is:

```sql
CREATE TABLE `nucleotide_names` (
    `abbreviation` TEXT,
    `full_name` TEXT NOT NULL,
    PRIMARY KEY(`abbreviation`)
)
```

And the data is:

```tsv
#abbreviation   full_name
A   Adenine
T  Thymine
G  Guanine
C  Cytosine
U  Uracil
```

For `example_annotator` to access the database it needs to be placed in to the directory `example_annotator/data`, producing the file structure:

```text
example_annotator/
    |───example_annotator.md
    |───example_annotator.yml
    |───example_annotator.py
    └───data/
        |───example_annotator.sqlite
```

Now the database will be available for querying/referencing in `example_annotator.py`.

## Adding the Code

Now that `example_annotator` has a data source, a user can begin adding code to the annotator's python module `example_annotator.py`.

At a high level, every annotator's python module performs the same process. First, the annotator accepts input data from cravat describing a gene/variant. Next, the annotator uses this information to search its data source's files for new, annotator-specific information on that variant/gene. Finally, if new information is found, the annotator returns the information and it is included the final Cravat report.

`cravat-admin new-annotator` will have automatically created `example_annotator.py`, which will contain a skeleton structure for an annotator:

```python
from cravat import BaseAnnotator

class CravatAnnotator(BaseAnnotator):

    def setup():
        # ... setup code will eventually go here ...
        pass

    def annotate(input_data, secondary_data=None):
        out = {}
        # ... annotate code will eventually go here ...
        return out

    def cleanup():
        # ... cleanup code will eventually go here ...
        pass
```

Every Cravat annotator's python module will be a sub-class of the base-class `BaseAnnotator` which implements the instance methods [`setup`](#setup), [`annotate`](#annotate), and [`cleanup`](#cleanup).

- `setup` is used to create initialize data sources, including loading information from files, and opening database connections.
- `annotate` is called by the BaseAnnotator as it loops over the input file, and is where the annotator looks up additional information from the data sources.
- `cleanup` is used for any post-processing following all executions of `annotate`, and is mainly used to close down any file-handlers and/or database connections opened in `setup`.

More detailed descriptions of the uses of each of these methods can be found in the [`annotator.py`](./Annotator-Reference#annotatorpy).

## The config file

`cravat-admin new-annotator` will also have created a yaml file called `example_annotator.yml`. This is the config file for the annotator. It tells the cravat system what data to send to the annotator, and what data to expect back. The template yaml file is well commented, and those instructions wont be fully repeated here. The only necessary edits are to the `output_columns` key. It should be changed to describe the three outputs this annotator is creating. The end result should be as follows:

```yaml
output_columns:
- name: start_fraction
  title: Chrom start fraction
  type: float
- name: verbose_ref
  title: Full nucleotide reference
  type: string
- name: ref_len
  title: Reference length
  type: int
```

The `title`, `description`, and `developer` keys may also be edited, but aren't essential to the annotator's function.

A full list of accepted and required YAML properties can be found at the [`annotator.yml`](./Annotator-Reference#annotatoryml) reference documentation.

### setup

`example_annotator` will need to access both `example_annotator.sqlite` and `nucleotide_name.tsv`.

Cravat will make a sqlite connection to a sqlite file in the data directory that shares the annotators name. So, because our database is located at `/data/example_annotator.sqlite`, a `sqlite3.Connection` instance called `self.dbconn` and a `sqlite3.Cursor` instance called `self.cursor` will be automatically opened. This can be verified with the following two assert statments in `setup`.

```python
def setup():
        # Verify the connection and cursor exist.
        assert isinstance(self.dbconn, sqlite3.Connection)
        assert isinstance(self.cursor, sqlite3.Cursor)
```

### annotate

The `annotate` method is called once for each line of the input file. Input files for variant annotators like this one contain 5 data values per line. These values are passed into the `annotate` method as a positional argument called `input_data` which is a dictionary. The following is an example or a 3 base indel:

```python
{
    'uid' : 1, #The internal id of this input line. Seldom used.
    'chrom' : 'chr1', # The chromosome name
    'pos' : 112233445, # The genomic position of the first affected nucleotide
    'ref_base' : 'ATT', # The reference bases
    'alt_base' : 'TCA', # The alternate bases
}
```

 Initially, the annotate method simply creates an empty dictionary called `out` and returns it. We want to compute the three return values and add them to `out` using the right keys. The keys of the returned dictionary must **exactly** match the output column names defined in the yml file. Omitted names will be filled with blank values, and extra names will be ignored. For this input, the annotate method should return the a dictionary like this:

```python
{
    'start_fraction' : 0.4508156250735319,
    'verbose_ref' : 'AdenineThymineThymine',
    'ref_len' : 3
}
```

Because the data used for this annotator is small, it would be more performant for us to load the data in the database into python in the setup method, instead of doing a series of queries. We are not doing so in this tutorial because it would not be feasible for a larger data set, but the reader may do so if they choose.

To compute and add the return values, add the following code to the `annotate` method.

#### start_fraction

We need to fetch the chromosome length from the database, then use that and `input_data['pos']` to calculate `start_fraction`.

```python
###### Get start_fraction
# input_data['chrom'] is formatted as chr1, chr2, chrX etc. The chrom
# column of the database omits the 'chr'. Need to convert formats.
chrom = input_data['chrom'].replace('chr','')
# Construct the query as a string
length_query = 'select len from chrom_length where chrom="%s"' %chrom
# Execute the query and store the result, if it exists.
self.cursor.execute(length_query)
length_result = self.cursor.fetchone()
if len(length_result) > 0:
    chrom_length = length_result[0]
    start_fraction = input_data['pos']/chrom_length
else:
    start_fraction = None
out['start_fraction'] = None
```

#### verbose_ref

Getting the full nucleotide names will be require more queries. We can loop through `input_data['ref_base']` and convert each nucletide to it's full name to create `verbose_ref`.

```python
##### Get verbose_ref
verbose_ref = ''
for abbv in input_data['ref_base']:
    verbose_ref_query = 'select full_name from nucleotide_names where abbreviation="%s"' %abbv
    self.cursor.execute(verbose_ref_query)
    verbose_ref_result = self.cursor.fetchone()
    if verbose_ref_result is not None:
        verbose_ref += verbose_ref_result[0]
out['verbose_ref'] = verbose_ref
```

#### ref_len

Calculating ref_len is easy. Simply get the length of `input_data['ref_base']`. However, in an insertion, the ref_base will be `'-'`, so replace those with an empty string before calculating length.

```python
##### Get ref_len
cleaned_ref_base = input_data['ref_base'].replace('-','')
out['ref_len'] = len(cleaned_ref_base)
```

Now `out` will contain all three values and can be returned.

### cleanup

The last method in `my_annotator.py` is the `cleanup` method. This method performs post-processing steps, such as shutting down database connections or file-handlers. In this example there is no need to close the connection to `my_annotator.sqlite`. In the same way Cravat automatically opens a connection to a module-named database, it will also automatically close it. Additionally, the file-handler to `nucleotide_name.tsv` was already closed in `setup`. This means the `cleanup` method for `my_annotator.py` is simply:

```python
def cleanup():
    pass
```

With this last step, `my_annotator` is now a fully functioning annotator, ready to integrate into Cravat.

## Running and Debugging

To run only this annotator, use the -a flag of cravat. Assuming that your input file is called `input.txt`:

```bash
$ python input.txt -a example_annotator
```

Three files will be created that are specific to this annotator.

- input.txt.example_annotator.var is the primary result file
- input.txt.example_annotator.err is the err file, it contains short descriptions of any lines that caused an error
- input.txt.example_annotator.log is the annotator log file. It will have tracebacks of any errors that occured in annotate.

To debug an annotator, messages can be written to the log file by using `self.logger` within the annotator.

```python
def annotate(input_data, secondary_data=None):
    #### code
    self.logger.info(str(input_data))
    #### code
```

More information about the logging utility is available [here](https://docs.python.org/3.6/library/logging.html#logging.Logger).

`cravat` runs individual annotator as subprocesses. To see the system command that runs your annotator, add the `-v` flag to your `cravat` command.
