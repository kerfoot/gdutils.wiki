> [Wiki](https://github.com/kerfoot/gdutils/wiki) ▸ [Cookbook](https://github.com/kerfoot/gdutils/wiki/Cookbook) ▸ **Quick Start**

# [GdacClient API Documentation](https://github.com/kerfoot/gdutils/wiki/GdacClient-Class)

Quick start guide for getting up and running...

# Contents
+ [Installation](#installation)
+ [Querying Glider DAC Datasets](#querying-glider-dac-datasets)
+ [Visualizing Results](#visualizing-results)

## Installation

Conda:

    > git clone https://github.com/kerfoot/gdutils.git
    > cd ./gdutils
    > conda env create -f environment.yml

You'll need to add this path to your PYTHONPATH in order import the package from within python.  Conda provides [instructions on how to do this](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#saving-environment-variables).

## Querying Glider DAC Datasets

Next, we'll want to connect to the [Glider DAC ERDDAP server](https://gliders.ioos.us/erddap) using the [GdacClient class](https://github.com/kerfoot/gdutils/blob/master/gdutils/__init__.py#L14):

    > from gdutils import GdacClient
    >
    > client = GdacClient()

You are now connected to the server but you need to perform a dataset search in order to work with one or more datasets.  This is accomplished via the [search_datasets()](https://github.com/kerfoot/gdutils/wiki/GdacClient-Class#search_datasets) method.  This method performs an ERDDAP advanced search to find either all of the datasets on the server or a subset meeting a particular criteria (time bounds, text search, bounding box, etc.).

Here's how we fetch all of the dataset records:

    > client.search_datasets()

Be patient, the search may take a few minutes if you're grabbing all of the datasets:

    > client
    <GdacClient(server='https://gliders.ioos.us/erddap', response='csv', num_datasets=557)>

Here we see we have access to 557 real-time datasets.  The majority of the [properties](https://github.com/kerfoot/gdutils/wiki/GdacClient-Class#properties) and non-plotting [methods](https://github.com/kerfoot/gdutils/wiki/GdacClient-Class#methods) return either a Pandas DataFrame or Series, which allows for quick slicing, dicing and indexing using normal Pandas kung fu.

## Visualizing Results
