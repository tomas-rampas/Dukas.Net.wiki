### Refactor resampling
The resampling process loads all data into the memory. This is not effective. A continuous reader needs to be introduced, so it reads only a portion of the date range.