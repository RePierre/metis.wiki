Here are the steps to setup your project

1. Git clone the latest version of the project.

2. Install latest version of Python 3 and create a virtual environment.
* [https://docs.python.org/3/tutorial/venv.html](https://docs.python.org/3/tutorial/venv.html)
* [https://stackoverflow.com/questions/23842713/using-python-3-in-virtualenv](https://stackoverflow.com/questions/23842713/using-python-3-in-virtualenv)

3. Install the project via pip by going to the pipeline folder (`[..]/metis/pipeline`) and running `pip install -e .`. Note that `-e` stands for interactive installation (once a file is updated there is no need to install again).

4. Download `wordnet` corpus for `nltk`. 
* With the virtual environment activated run:
```
$ python
```
* In the python console run:
```
>>> import nltk
>>> nltk.download('wordnet')
```
5. Run pipeline steps:
* For the parser:
  - To save results on disk run `python [..]/metis/pipeline/parsers/pmc_oa.py --input_path [..]/pmc_oa/small_samples --output_path [..]/pmc_oa/out`
  - To save results to Mongo DB run `python [..]/metis/pipeline/parsers/pmc_oa.py --input_path [..]/pmc_oa/small_samples --mongodb_host mongodb://localhost/pmc_oa`
* For location identification run `python [..]/metis/pipeline/enrichments/location_identification.py --input_path [..]/pmc_oa/out --output_path [..]/pmc_oa/out_enrichment --grid_data_path [..]/metis/pipeline/enrichments/grid_data/grid.csv`

**Note** Paths are user-specific so please adapt them accordingly.