> [Wiki](https://github.com/kerfoot/gdutils/wiki) ▸ [GdacClient Class](https://github.com/kerfoot/gdutils/wiki/GdacClient-Class) ▸ **Core Data Structures**

This page presents a detailed explanation and discussion of the core [pandas DataFrames](https://pandas.pydata.org/docs/reference/frame.html) stored and used internally by the [GdacClient Class](https://github.com/kerfoot/gdutils/wiki/GdacClient-Class) to create calendars and plot track maps.

The data structures are transformed through indexing and the [DataFrame.groupby()](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.groupby.html?highlight=groupby#pandas.DataFrame.groupby) method, followed by one or more [operators](https://pandas.pydata.org/pandas-docs/stable/user_guide/groupby.html) and, finally, unstacking the resulting data frame.

# Contents
+ [GdacClient.datasets_days](#datasets_days)
+ [GdacClient.datasets_profiles](#datasets_profiles)
+ [GdacClient.daily_profile_positions](#daily_profile_positions)

## datasets_days

DataFrame containing a column for each fetched deployment and indexed by date (YYYY-mm-dd).  A cell either contains a NaN or a 1, indicating that the deployment was not active or active, respectively, on that date.

|index            |bios_jack-20200605T1613|  cp_339-20200613T2009  |usf-gansett-20200519T1200|
|------------|-----------------------:|-------:|-------------------------:|
|2019-07-18  |                    NaN|  NaN  |                      NaN|
|2019-07-19  |                    NaN|  NaN  |                      NaN|
|2019-07-20  |                    NaN|  NaN  |                      NaN|
|2019-07-21  |                    NaN|  NaN  |                      NaN|
|2019-07-22  |                    NaN|  NaN  |                      NaN|
|            |                    ...|  ...  |                      ...|
|2020-07-06  |                    NaN|  1.0  |                      NaN|
|2020-07-07  |                    NaN|  1.0  |                      NaN|
|2020-07-08  |                    NaN|  1.0  |                      NaN|
|2020-07-09  |                    NaN|  1.0  |                      NaN|
|2020-07-10  |                    NaN|  1.0  |                      NaN|

## datasets_profiles

DataFrame containing a column for each fetched deployment and indexed by date (YYYY-mm-dd). Each cell contains either NaN or the total number of profiles on the date.

|index            |bios_jack-20200605T1613|  cp_339-20200613T2009  |usf-gansett-20200519T1200|
|------------|-----------------------:|-------:|-------------------------:|
|2019-07-18  |                    NaN|  NaN  |                      NaN|
|2019-07-19  |                    NaN|  NaN  |                      NaN|
|2019-07-20  |                    NaN|  NaN  |                      NaN|
|2019-07-21  |                    NaN|  NaN  |                      NaN|
|2019-07-22  |                    NaN|  NaN  |                      NaN|
|            |                    ...|  ...  |                      ...|
|2020-07-06  |                    NaN|  162.0  |                      NaN|
|2020-07-07  |                    NaN|  102.0  |                      NaN|
|2020-07-08  |                    NaN|  70.0  |                      NaN|
|2020-07-09  |                    NaN|  69.0  |                      NaN|
|2020-07-10  |                    NaN|  31.0  |                      NaN|

## daily_profile_positions

