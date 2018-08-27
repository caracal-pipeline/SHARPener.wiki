[**Sharpener_default.yml**](https://github.com/Fil8/SHARPener/blob/master/sharpener_default.yml)

```
general:
    __helpstr: General input directories and filenames
    workdir: /Users/maccagni/Projects/FornaX/ATCA/ # full path to working directory
    contname: cont/cont_im.fits 
    cubename: cube/mfs_atca.fits 
    verbose: False 
```
* **general**:  
    * workdir: full path to working directory (`full_path`)
    * contname:  name of input continuum image (`full_path`)
    * cubename: name of input datacube (`full_path`)
    * verbose: if True warnings and Miriad outputs are printed on terminal (`True/False`)
```
source_catalog: 
    __helpstr: Find sources in a f.o.v. from source_catalog 
    enable: false
    catalog: NVSS 
    width: 5.2d 
    thresh: 30 
    centre_coord: ['03:40:0.989', '-35:28:34.53'] #RA(hms):DEC(hms) centre of the field for catalog query
```
* **source_catalog**: find sources in a f.o.v. from source_catalog 
    * catalog: NVSS or SUMSS are allowed (`str`)
    * width:  field of view in degrees (`floatd`)
    * thresh: 30 threshold for catalog query [mJy] (`int`)
    * centre_coord: RA and DEC coordinates centre of the field for catalog query (`['HH:MM:SS.s', '±DD:MM:SS.s'] `)
```
simulate_continuum:
    __helpstr: Simulate continuum from source catalog output
    enable: false #if True this module is enabled. Will simulate continuum given the output of source_catalog
```
* **simulate_continuum**: simulate continuum from source catalog output
    * enable: if True this module is enabled. Will simulate continuum given the output of source_catalog 
```    
source_finder: 
    __helpstr: Find sources in continuum image using miriad imsad 
    enable: true 
    region: null 
    clip: 5e-3  
    options: null 
```
* **source_finder**: find sources in continuum image using `MIRIAD imsad` 
    * region: subregion where to find sources in continuum image `[xmin,xmax,ymin,ymax]` 
    * clip: 5e-3  threshold for finding sources in continuum image [Jy]
    * options: _to be completed_
``` 
spec_ex: 
    __helpstr: Extract spectra from datacube 
    enable: true 
    chrom_aberration: false 
    zunit: m/s #z-units of the datacube
    flag_chans: null 
```
* **spec_ex**: extract spectra from datacube
    * chrom_aberration: correct for chromatic aberration of datacube while extracting the spectrum (`True/False`)
    * zunit: z-units of the datacube
    * flag_chan: channel interval to be flagged on the spectrum `[zmin,zmax], null`
```
polynomial_subtraction: 
    __helpstr: Subtract polynomial from spectrum to improve continuum subtraction
    enable: false
    degree_pol: 6 
```
* **polynomial_subtraction**: subtract polynomial from spectrum to improve continuum subtraction
    * degree_pol: degree of polynomial to fit to continuum signal (`int`)

```
hanning:
    __helpstr: Hanning smoothing spectrum
    enable: false
    window: 3 
```
* **hanning**: hanning smoothing spectrum
    * window: window size for hanning (`int`)

```
abs_plot: 
    __helpstr: plot spectra from a given folder
    enable: false
    title: null
    redshift_sources: [800 2200]
 ```
* **abs_plot**: plot spectra from a given folder
    * title: title of plots
    * redshift_sources: redshift of sources to be marked by a vertical dashed line in plots
```