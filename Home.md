# QC US Module

## Summary
This is a simplified version of US_AirReverberations. This QC module for Ultra Sound analyses the pattern of reverberations in air. Analysis is done in two parts: a uniformity analysis and a sensitivity analysis. The results of the QC are strongly dependent on the probe and the acquisition protocol used. The uniformity analysis looks for vertical lines with diminished response. The sensitivity analysis only reports the height of the reverberation pattern, so not much of an analysis.

## Status
Validating

## Dependencies
### Packages (apt/yum)

* tesseract-ocr
* tesseract-ocr-eng

### Packages (pip)

* pyocr

## Acquisition protocol
US machines have many different applications (acquisition protocols, or presets) and a user is used to change many settings to optimize the displayed image. For QC it is vital that all image acquisition parameters are constant between QC acquisitions. 

The exact choice for the acquisition parameters should not matter too much, but since the objective is to detect flaws, it is recommended to pick settings that do not try to enhance an image.

As a guideline, the QC acquisition protocol can be build as follows. Notice that each probe should have its own QC protocol.

1. Choose the most used preset for the probe; e.g. for C5-1 pick the Generic Abdomen preset.
2. Choose a Linear LUT; e.g. for Philips this is M3.
3. Choose full sector width (all crystals should be used)
4. Switch off all fancy settings like Harmonics, XRes, SonoCT, AutoQuality etc. This is important, as using Harmonics will general result in nicer images, it will also confound small faults in the probe.
5. Switch off persistence
6. Prefer the Res(olution) setting over the Gen(eric) and Pen(etration).
7. Prefer Resolution over Speed
8. Pick a power of 0 dB
9. Do not use color maps (Chroma)
10. Pick a zoom that is as large as possible, but it should not result in a any objects or annotations to overlap the reverberation pattern.
11. Choose a fixed dynamic range (sometimes called compression) ; e.g. 55 for Philips.
12. Choose a gain that does just not result in clipping of high intensities. Note this gain, because it will be one of the few remaining user variables.
13. Store the above settings to a new preset, so each QC acquisition uses those settings.

As it is common practice to exchange probes between machines, mark the probes so that each time a QC acquisition is performed with a probe, it is used with the same machine.

Before making a QC acquisition, make sure that:

1. The particular probe is connected to the same machine as before.
2. The probe is properly connected, and the lens is clean.
3. All TGC settings are set to neutral.
4. The correct QC protocol is selected.
5. The correct Gain is selected.

## Selector
### input data
The analysis module expects a dicom_instance.

### config
Several config.json files for analysis at dicom_instance level are provided. Most configs are for Philips machines. Generally each probe for a specific machine has its own config and its own selector.

The config describes four different actions for the module:

* **acqdatetime** Extracts the correct data/time for the analysed dicom file. Does not take any parameters.
* **header_series** Extracts several tags from the analysed dicom file, that can be used to validate if the correct acquisition protocol has been used. The only parameter is "auto_suffix".
* **ocr_series** Extracts textual regions from the image and uses OCR for analysis. Very useful because mostly the interesting acquisition settings are not stored in dicom tags. Several parameters to mark different parts of the image for OCR.
* **qc_series** The actual image analysis. The parameters for this action mostly tune the correct part of image to be analysed (e.g. what part of the reverberation pattern to use for uniformity and sensitivity analysis, and also a bounding box for the reverberation pattern can be defined if automatic detection fails). Also it is possible to set the weak and dead element levels.

### meta
For a true crystal performance analysis, it is common to use 0.5 and 0.3 as the fractions of the average response to define "weak" and "dead" elements, respectively. As the reverberation patterns are an indirect measure of the crystal performance, those fractions should probably be adjusted. Moreover, because acquisition protocol differ between manufacturers and models, there are probably no generic action limits for the different actions. By default the fractions 0.5 and 0.3 are (still) used, but they should be adjusted to the local situation.

### rules
The choice of selection rules depends on the machine and how the data from the machine is transported to the WAD-QC server. If available, useful tags can be RemoteAET, StationName, PatientName, DeviceSerialNumber, TransducerData.

## Analysis
The workflow of the analysis module is:

1. Segment the air reverberation pattern from the image.
2. Straighten the reverberation pattern if a curved probe was used.
3. Uniformity analysis (horizontal): analyse local differences in intensity.
4. Sensitivity analysis (vertical): find the depth/height of the reverberation pattern.

### Segment air reverberation pattern
Using a connected components analysis, the air reverberation pattern is selected. 

If the acquisition protocol is wrong this can fail. For example the wrong power or gain might result clipping of pixel values, so that either an area with noise is identified as part of the reverberation pattern, or rings of the reverberation pattern are no longer connected. Also the wrong zoom level can result annotations to overlap the reverberation pattern.

### Straightening the curve
A circle is fitted through the top part of the reverberation pattern. If a good fit is found, the results are used to straighten the image; a bad fit is interpreted as if a linear probe was used. 

The acquisition protocol should be such that the top part of the reverberation pattern is well described; if needed a number of lines to skip can be defined in the config: vcor_px.

### Sensitivity analysis
Only the middle 33% (i.e. ignoring the left and right side) of the straightened reverberation pattern is analysed. The total height of this profile is reported.

### Uniformity analysis
Depending on the config a certain part of the reverberation pattern is used for uniformity analysis. Sensible choices for the vertical range at least three rings. A horizontal profile is build by averaging the selected image part in the vertical direction and normalizing on the average value of the found profile.

[[images/uniformity.jpg|uniformity.jpg]]

The horizontal profile is analyzed for the full width of the profile, as well as restricted to the outer 20% (0-10%+90-100%), the intermediate 20% (10-20%+80-90%), the inner 80% (10-90%), the inner 40% (30%-70%). The average response over the full width (avg_full) is calculated, and the number of (adjacent) lines below f_weak*avg_full and below f_dead*avg_full are calculated for each range. The relative minimum, maximum and average (compared to avg_full) for each range is also calculated. 


## Results
From testing on several hundreds of dicom files of combinations of Philips machines and probes, it looks like the following measures are most sensitive for fault detection:

### DeadElements inner 80pct
`unif_dead_10_90`
Counts the number of dead lines in the inner part of the probe. Depends on `f_dead`. 

### DeadElements outer 20pct
`unif_dead_*00_10`
Counts the number of dead lines in the outer part of the probe. Depends on `f_dead`. 

### WeakNeighbors inner 80pct
`unif_weak_10_90`
Counts the number of adjacent weak lines in the inner part of the probe. Depends on `f_weak`. 

In addition the following are useful to track whether a probe deteriorates slowly.

### Weakest element inner 80pct
`unif_relmin_10_90`
The response of weakest element of the inner part of the prob relative to avg_full. Can be used to find a more appropriate value for `f_weak` and `f_dead`.

### SignalStrength outer 20pct
`unif_relmean_*00_10'`
The average response of the outer 20% of the probe relative to avg_full. Can be used to determine if the edges are getting more or less enhanced over time.

