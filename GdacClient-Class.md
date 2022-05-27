> [Wiki](https://github.com/kerfoot/gdutils/wiki) ▸ **GdacClient Class**

# GdacClient Class
+ [Instantiation](#instantiation)
+ [Methods](#methods)
    + [search_datasets()](#search_datasets)
    + [get_glider_datasets()](#get_glider_datasets)
    + [get_dataset_info()](#get_dataset_info)
    + [get_dataset_profiles()](#get_dataset_profiles)
    + [get_dataset_time_coverage()](#get_dataset_time_coverage)
    + [get_dataset_time_series()](#get_dataset_time_series)
    + [get_dataset_ymd_profiles_calendar()](#get_dataset_ymd_profiles_calendar)
    + [get_dataset_ym_profiles_calendar()](#get_dataset_ym_profiles_calendar)
    + [get_dataset_md_profiles_calendar()](#get_dataset_md_profiles_calendar)
    + [plot_yearly_totals()](#plot_yearly_totals)
+ [Properties](#properties)
    + [datasets](#datasets)
    + [datasets_profiles](#datasets_profiles)
    + [datasets_days](#datasets_days)
    + [dataset_ids](#dataset_ids)
    + [deployments_per_yyyymmdd](#deployments_per_yyyymmdd)
    + [deployments_per_year](#deployments_per_year)
    + [e](#e)
    + [gliders](#gliders)
    + [glider_days_per_yyyymmdd](#glider_days_per_yyyymmdd)
    + [glider_days_per_year](#glider_days_per_year)
    + [last_request](#last_request)
    + [md_deployments_calendar](#md_glider_days_calendar)
    + [md_glider_days_calendar](#md_glider_days_calendar)
    + [md_profiles_calendar](#md_profiles_calendar)
    + [profiles_per_year](#profiles_per_year)
    + [profiles_per_yyyymmdd](#profiles_per_yyyymmdd)
    + [ymd_profiles_calendar](#ymd_profiles_calendar)
    + [ymd_glider_days_calendar](#ymd_glider_days_calendar)
    + [ymd_deployments_calendar](#ymd_glider_days_calendar)
    + [ym_deployments_calendar](#ym_glider_days_calendar)
    + [ym_glider_days_calendar](#ym_glider_days_calendar)
    + [ym_profiles_calendar](#ym_profiles_calendar)
    + [yearly_counts](#yearly_counts)

## Instantiation

Python's logging package is used for logging. Set up logging first:

    > log_level = getattr(logging, 'INFO')
    > log_format = '%(asctime)s:%(module)s:%(levelname)s:%(message)s [line %(lineno)d]'
    > logging.basicConfig(format=log_format, level=log_level)

Next, create an instance of the client using:

    > client = GdacClient()

You are now connected to the server but you need to perform a dataset search in order to work with one or more datasets.  This is accomplished via the [search_datasets()](https://github.com/kerfoot/gdutils/wiki/GdacClient-Class#search_datasets) method.  This method performs an ERDDAP advanced search to find either all of the datasets on the server or a subset meeting a particular criteria (time bounds, text search, bounding box, etc.).

## Methods

### _search_datasets()_
[top](#gdacclient-class)

Advanced search of the ERDDAP server for glider datasets.  All real-time datasets are returned if no arguments are specified.  Use the search_for='SEARCH_PARAMETER' argument for a free text search, i.e.:

    > client.search_datasets(search_for='ru28')

or a dictionary of any/all of the following keys mapped to a value:

+ standard_name
+ min_lon
+ max_lon
+ min_lat
+ max_lat
+ min_time
+ max_time

For this discussion, we will select all deployments from the 2021 Atlantic Hurricane season:

    > parameters = {'min_lon': -98.0,
                    'max_lon': -60.0,
                    'min_lat': 15.0,
                    'max_lat': 48.0,
                    'min_time': '2021-06-01T00:00:00Z',
                    'max_time': '2021-11-30T00:00:00Z',
      }

    > client.search_datasets(params=parameters)

The details of the searches performed are [discussed here](https://github.com/kerfoot/gdutils/wiki/Quick-Start-Guide#querying-glider-dac-datasets). The results of the searches are joined on dataset ID and are stored in [client.datasets](#datasets).  Only the datasets returned by the search are available for subsequent methods.

This search returns a pandas DataFrame containing 85 deployments:

    > client.datasets.info()

    <class 'pandas.core.frame.DataFrame'>
    Index: 85 entries, angus-20211110T0000 to usf-stella-20210702T1200
    Data columns (total 25 columns):
     #   Column           Non-Null Count  Dtype              
    ---  ------           --------------  -----              
     0   glider           85 non-null     object             
     1   wmo_id           85 non-null     object             
     2   start_date       85 non-null     datetime64[ns, UTC]
     3   end_date         85 non-null     datetime64[ns, UTC]
     4   deployment_lat   85 non-null     float64            
     5   deployment_lon   85 non-null     float64            
     6   lat_min          85 non-null     float64            
     7   lat_max          85 non-null     float64            
     8   lon_min          85 non-null     float64            
     9   lon_max          85 non-null     float64            
     10  num_profiles     85 non-null     int64              
     11  days             85 non-null     int64              
     12  subset           85 non-null     object             
     13  tabledap         85 non-null     object             
     14  make_a_graph     85 non-null     object             
     15  files            85 non-null     object             
     16  title            85 non-null     object             
     17  summary          85 non-null     object             
     18  fgdc             85 non-null     object             
     19  iso_19115        85 non-null     object             
     20  info             85 non-null     object             
     21  background_info  85 non-null     object             
     22  rss              85 non-null     object             
     23  email            85 non-null     object             
     24  institution      85 non-null     object             
    dtypes: datetime64[ns, UTC](2), float64(6), int64(2), object(15)
    memory usage: 19.8+ KB

### _get_glider_datasets()_
[top](#gdacclient-class)

Returns a DataFrame containing the dataset summaries for each dataset with the specified glider name. Only deployments that were returned in the [search_datasets()](#search_datasets) are searched.

    > client.get_glider_datasets('ru29')
                       glider   wmo_id  ...                                              email         institution
    dataset_id                          ...                                                                       
    ru29-20210630T1343   ru29  4802960  ...  https://gliders.ioos.us/erddap/subscriptions/a...  Rutgers University
    ru29-20210908T1943   ru29  4802960  ...  https://gliders.ioos.us/erddap/subscriptions/a...  Rutgers University

    > client.get_glider_datasets('ru29').info()
    <class 'pandas.core.frame.DataFrame'>
    Index: 2 entries, ru29-20210630T1343 to ru29-20210908T1943
    Data columns (total 25 columns):
     #   Column           Non-Null Count  Dtype              
    ---  ------           --------------  -----              
     0   glider           2 non-null      object             
     1   wmo_id           2 non-null      object             
     2   start_date       2 non-null      datetime64[ns, UTC]
     3   end_date         2 non-null      datetime64[ns, UTC]
     4   deployment_lat   2 non-null      float64            
     5   deployment_lon   2 non-null      float64            
     6   lat_min          2 non-null      float64            
     7   lat_max          2 non-null      float64            
     8   lon_min          2 non-null      float64            
     9   lon_max          2 non-null      float64            
     10  num_profiles     2 non-null      int64              
     11  days             2 non-null      int64              
     12  subset           2 non-null      object             
     13  tabledap         2 non-null      object             
     14  make_a_graph     2 non-null      object             
     15  files            2 non-null      object             
     16  title            2 non-null      object             
     17  summary          2 non-null      object             
     18  fgdc             2 non-null      object             
     19  iso_19115        2 non-null      object             
     20  info             2 non-null      object             
     21  background_info  2 non-null      object             
     22  rss              2 non-null      object             
     23  email            2 non-null      object             
     24  institution      2 non-null      object             
    dtypes: datetime64[ns, UTC](2), float64(6), int64(2), object(15)
    memory usage: 416.0+ bytes

### _get_dataset_info()_
[top](#gdacclient-class)

Shortcut method to return the entry from [client.datasets_info](#datasets_info) corresponding the specified dataset_id:

    > client.get_dataset_info('ru29-20191010T1932')
                    0
    subset          https://gliders.ioos.us/erddap/tabledap/ru29-2...
    tabledap        https://gliders.ioos.us/erddap/tabledap/ru29-2...
    make_a_graph    https://gliders.ioos.us/erddap/tabledap/ru29-2...
    files           NaN
    title           ru29-20191010T1932
    summary         The Challenger Glider Mission is a re-creation...
    fgdc            https://gliders.ioos.us/erddap/metadata/fgdc/x...
    iso_19115       https://gliders.ioos.us/erddap/metadata/iso191...
    info            https://gliders.ioos.us/erddap/info/ru29-20191...
    background_info http://data.ioos.us/gliders/erddap/
    rss             https://gliders.ioos.us/erddap/rss/ru29-201910...
    email           https://gliders.ioos.us/erddap/subscriptions/a...
    institution     Rutgers University
    dataset_id      ru29-20191010T1932

### _get_dataset_profiles()_
[top](#gdacclient-class)

Fetch the metadata (midpoint time, latitude, longitude, etc.) for each profile contained in the dataset identified by the dataset id:

    > client.get_dataset_profiles('ru29-20210630T1343')
                                latitude  longitude  profile_id   wmo_id
    time                                                                
    2021-06-30 13:57:39+00:00  18.169501 -64.836060  1625061473  4802960
    2021-06-30 14:17:03+00:00  18.168470 -64.833022  1625061474  4802960
    2021-06-30 15:03:57+00:00  18.166206 -64.831898  1625061475  4802960
    2021-06-30 15:48:33+00:00  18.163772 -64.824076  1625061476  4802960
    2021-06-30 16:57:18+00:00  18.159956 -64.818818  1625072202  4802960
                                  ...        ...         ...      ...
    2021-07-14 13:32:01+00:00  18.134662 -63.854772  1626266910  4802960
    2021-07-14 13:49:58+00:00  18.132898 -63.857824  1626266911  4802960
    2021-07-14 14:03:47+00:00  18.132133 -63.859666  1626266912  4802960
    2021-07-14 14:28:06+00:00  18.129329 -63.863939  1626270702  4802960
    2021-07-14 14:37:17+00:00  18.128875 -63.865054  1626270703  4802960
    [259 rows x 4 columns]

### _get_dataset_time_coverage()_
[top](#gdacclient-class)

Get the start date, end date and wmo id (if specified) for the dataset specified by the dataset id:

    > client.get_dataset_time_coverage('ru29-20191010T1932')

    start_date    2021-06-30 13:57:39+00:00
    end_date      2021-07-14 14:37:17+00:00
    wmo_id                          4802960
    Name: ru29-20210630T1343, dtype: object

### _get_dataset_time_series()_
[top](#gdacclient-class)

Load the time-series for the specified variables into a DataFramee.  The depth variable is always included in the resulting DataFrame.

    > dataset_id = 'ru29-20210630T1343'
    
    > client.get_dataset_time_series(dataset_id, ['profile_id', 'temperature'])
                          temperature      depth  profile_id
    precise_time                                            
    2021-06-30T13:48:09Z      28.1448   4.065410  1625061473
    2021-06-30T13:48:21Z      28.1430   5.864502  1625061473
    2021-06-30T13:48:33Z      28.1412   8.031343  1625061473
    2021-06-30T13:48:45Z      28.1307  10.287616  1625061473
    2021-06-30T13:48:57Z      28.1309  12.712833  1625061473
                               ...        ...         ...
    2021-07-14T14:42:26Z      28.2271   6.043429  1626270703
    2021-07-14T14:42:28Z          NaN        NaN  1626270703
    2021-07-14T14:42:38Z      28.2462   4.472950  1626270703
    2021-07-14T14:42:47Z          NaN        NaN  1626270703
    2021-07-14T14:42:50Z      28.2589   2.932278  1626270703
    [127797 rows x 3 columns]


### _get_dataset_ymd_profiles_calendar()_
[top](#gdacclient-class)

Return the year/month/day profiles calendar for the specified dataset_id, which must have been returned by [client.search_datasets()](#search_datasets). A [calendar](https://github.com/kerfoot/gdutils/wiki/Core-Data-Structures#calendars) DataFrame suitable for plotting via [plot_calendar](#plot_calendar) is returned.

### _get_dataset_ym_profiles_calendar()_
[top](#gdacclient-class)

Return the year/month profiles calendar for the specified dataset_id, which must have been returned by [client.search_datasets()](#search_datasets). A [calendar](https://github.com/kerfoot/gdutils/wiki/Core-Data-Structures#calendars) DataFrame suitable for plotting via [plot_calendar](#plot_calendar) is returned.

### _get_dataset_md_profiles_calendar()_
[top](#gdacclient-class)

Return the month/day profiles calendar for the specified dataset_id, which must have been returned by [client.search_datasets()](#search_datasets). A [calendar](https://github.com/kerfoot/gdutils/wiki/Core-Data-Structures#calendars) DataFrame suitable for plotting via [plot_calendar](#plot_calendar) is returned.

### _plot_yearly_totals()_
[top](#gdacclient-class)

Display bar chart plots of total number of datasets, glider days and profiles, grouped by year:

    > client.plot_yearly_totals()
    > plt.show()

![datasets calendar](https://github.com/kerfoot/gdutils/blob/master/img/yearly_totals.png)

## Properties

### _datasets_
[top](#gdacclient-class)

Pandas DataFrame containing results from the ERDDAP server's advanced search along with number of profiles, time and geospatial coverages:

    > client.datasets.info()
    <class 'pandas.core.frame.DataFrame'>
    RangeIndex: 557 entries, 0 to 556
    Data columns (total 26 columns):
     #   Column           Non-Null Count  Dtype
    ---  ------           --------------  -----
     0   dataset_id       557 non-null    object
     1   glider           557 non-null    object
     2   wmo_id           557 non-null    object
     3   start_date       557 non-null    datetime64[ns, UTC]
     4   end_date         557 non-null    datetime64[ns, UTC]
     5   deployment_lat   557 non-null    float64
     6   deployment_lon   557 non-null    float64
     7   lat_min          557 non-null    float64
     8   lat_max          557 non-null    float64
     9   lon_min          557 non-null    float64
     10  lon_max          557 non-null    float64
     11  num_profiles     557 non-null    int64
     12  days             557 non-null    int64
     13  subset           557 non-null    object
     14  tabledap         557 non-null    object
     15  make_a_graph     557 non-null    object
     16  files            0 non-null      float64
     17  title            557 non-null    object
     18  summary          557 non-null    object
     19  fgdc             557 non-null    object
     20  iso_19115        557 non-null    object
     21  info             557 non-null    object
     22  background_info  557 non-null    object
     23  rss              557 non-null    object
     24  email            557 non-null    object
     25  institution      557 non-null    object
    dtypes: datetime64[ns, UTC](2), float64(7), int64(2), object(15)
    memory usage: 113.3+ KB

### _datasets_profiles_
[top](#gdacclient-class)

DataFrame containing daily profile counts for each dataset, grouped by and indexed by date.

### _datasets_days_
[top](#gdacclient-class)

DataFrame containing values of 1 for days each dataset includes, indexed by date.

### _dataset_ids_
[top](#gdacclient-class)

List of all ERDDAP dataset ids for each dataset returned by [client.search_datasets()](#search_datasets).

### _gliders_
[top](#gdacclient-class)

List of all gliders for which there is at least one dataset.

### _profiles_per_yyyymmdd_
[top](#gdacclient-class)

Series containing cumulative profile counts for all searched datasets, grouped by day:

    > client.profiles_per_yyyymmdd
    2009-05-17     20.0
    2009-05-18     47.0
    2009-05-19     51.0
    2009-05-20     25.0
    2009-05-21     24.0
                  ...
    2020-04-26    251.0
    2020-04-27    220.0
    2020-04-28    249.0
    2020-04-29    253.0
    2020-04-30    249.0
    Length: 3139, dtype: float64

### _profiles_per_year_
[top](#gdacclient-class)

Series containing cumulative profile counts for all searched datasets, grouped by year:

    > client.profiles_per_year
    2009      3067.0
    2010      8518.0
    2011      7833.0
    2012      8919.0
    2013     43190.0
    2014     49945.0
    2015    120639.0
    2016    154070.0
    2017    104623.0
    2018    195226.0
    2019    162050.0
    2020     34505.0
    dtype: float64

### _ymd_profiles_calendar_
[top](#gdacclient-class)

Returns a profiles [calendar](https://github.com/kerfoot/gdutils/wiki/Core-Data-Structures#calendars) DataFrame suitable for plotting via [plot_calendar](#plot_calendar).  The DataFrame has a (year, month) MultiIndex with columns corresponding to the days of the month.

### _ym_profiles_calendar_
[top](#gdacclient-class)

Returns a profiles [calendar](https://github.com/kerfoot/gdutils/wiki/Core-Data-Structures#calendars) DataFrame suitable for plotting via [plot_calendar]().  The DataFrame has a year Index with columns corresponding to the numeric months.

### _md_profiles_calendar_
[top](#gdacclient-class)

Returns a profiles [calendar](https://github.com/kerfoot/gdutils/wiki/Core-Data-Structures#calendars) DataFrame suitable for plotting via [plot_calendar]().  The DataFrame has a month Index with columns corresponding to the days of the month.

### _glider_days_per_yyyymmdd_
[top](#gdacclient-class)

Same as client.[profiles_per_yyyymmdd](#profiles_per_yyyymmdd) but for glider days.

### _glider_days_per_year_
[top](#gdacclient-class)

Same as client.[profiles_per_year](#profiles_per_year) but for glider days.

### _ymd_glider_days_calendar_
[top](#gdacclient-class)

Returns a glider days [calendar](https://github.com/kerfoot/gdutils/wiki/Core-Data-Structures#calendars) DataFrame suitable for plotting via [plot_calendar]().  The DataFrame has a (year, month) MultiIndex with columns corresponding to the days of the month.

### _ym_glider_days_calendar_
[top](#gdacclient-class)

Returns a glider days [calendar](https://github.com/kerfoot/gdutils/wiki/Core-Data-Structures#calendars) DataFrame suitable for plotting via [plot_calendar]().  The DataFrame has a year Index with columns corresponding to the numeric months.

### _md_glider_days_calendar_
[top](#gdacclient-class)

Returns a glider days [calendar](https://github.com/kerfoot/gdutils/wiki/Core-Data-Structures#calendars) DataFrame suitable for plotting via [plot_calendar]().  The DataFrame has a month Index with columns corresponding to the days of the month.

### _deployments_per_yyyymmdd_
[top](#gdacclient-class)

Same as client.[profiles_per_yyyymmdd](#profiles_per_yyyymmdd) but for deployments.

### _deployments_per_year_
[top](#gdacclient-class)

Same as client.[profiles_per_year](#profiles_per_year) but for deployments.

### _ymd_deployments_calendar_
[top](#gdacclient-class)

Returns a deployments [calendar](https://github.com/kerfoot/gdutils/wiki/Core-Data-Structures#calendars) DataFrame suitable for plotting via [plot_calendar]().  The DataFrame has a (year, month) MultiIndex with columns corresponding to the days of the month.

### _ym_deployments_calendar_
[top](#gdacclient-class)

Returns a deployments [calendar](https://github.com/kerfoot/gdutils/wiki/Core-Data-Structures#calendars) DataFrame suitable for plotting via [plot_calendar]().  The DataFrame has a year Index with columns corresponding to the numeric months.

### _md_deployments_calendar_
[top](#gdacclient-class)

Returns a deployments [calendar](https://github.com/kerfoot/gdutils/wiki/Core-Data-Structures#calendars) DataFrame suitable for plotting via [plot_calendar]().  The DataFrame has a month Index with columns corresponding to the days of the month.

### _yearly_counts_
[top](#gdacclient-class)

DataFrame containing all year counts:

    > client.yearly_counts
          deployments  glider days  profiles
    year
    2009            4           75      3067
    2010            6          181      8518
    2011           16          249      7833
    2012            7          180      8919
    2013           16          481     43190
    2014           38         2411     49945
    2015           87         5577    120639
    2016          103         6074    154070
    2017           99         6101    104623
    2018          123         7091    195226
    2019          105         6611    162050
    2020           35         1473     34505

### _e_
[top](#gdacclient-class)

The [erddapy](https://ioos.github.io/erddapy/).ERDDAP client used to create the ERDDAP API calls.

### _last_request_
[top](#gdacclient-class)

The last ERDDAP request made.
