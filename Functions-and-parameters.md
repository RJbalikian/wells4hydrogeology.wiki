# Functions and Parameters
The following functions and parameters are used in the w4h.run() workflow. These are also independent functions that can be run by themselves.

For w4h.run(), parameters with a double asterisk (**) are required (though may have a default value, see [here](https://rjbalikian.github.io/wells4hydrogeology/core.html), parameters with a single asterisk (*) can be specified and will be used in w4h.run(), and parameters with a + sign next to them are read in using the outputs from functions run previously in w4h.run(). The order of the functions here generally follows the order of the w4h.run() workflow

# Workflow
## file_setup()
w4h.file_setup() may run without a metadata 
    w4h.file_setup(
            **well_data: str or pathlib.PurePath(),
            **metadata: str, pathlib.PurePath(), or None = None,
            *data_filename: str = '*ISGS_DOWNHOLE_DATA*.txt',
            *metadata_filename: str = '*ISGS_HEADER*.txt',
            *log_dir: str, pathlib.PurePath(), or None = None,
            )

    read_raw_txt(data_filepath, metadata_filepath, data_cols=None, metadata_cols=None, xcol='LONGITUDE', ycol='LATITUDE', id_col='API_NUMBER', encoding='latin-1', verbose=False, log=False)