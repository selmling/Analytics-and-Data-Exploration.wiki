This page generally lists helpful python resources

- [How to run a python script](https://drive.google.com/file/d/1kTSkCxr2I8l1b1GuFXpeoelC1sRTaS4M/preview?usp=sharing)

- [How to convert ELAN files (.eaf) into data files (.csv)](https://github.com/selmling/Analytics-and-Data-Exploration/blob/master/eaf2csv.py)! and its README.md file

- [How to install python packages in the terminal](https://www.youtube.com/watch?v=jnpC_Ib_lbc) where the pip commands live: https://pypi.org/

- [How to run a jupyter notebook on a remote computer](http://danielhnyk.cz/running-ipython-notebook-different-computer/)

- [How to convert binary time series data stream to dataframe events](https://github.com/selmling/Analytics-and-Data-Exploration/wiki/Convert-binary-time-series-stream-to-event-dataframe)

- `mm:ss.ms` to seconds function:

  ```python
  def get_seconds(time_str):
    """Get Seconds from mm:ss.ms"""
    
    m, s, ms = time_str.replace('.', ':').split(':')
    return int(m) * 60 + int(s) + int(ms) / 100
   ```