Welcome to the MOST wiki!

The Canadian-Space-Agency (CSA) MOST Mission is the launch and operations of a micro-satellite space platform that houses a 15-cm telescope to continuously observe stars.  The primary goals of the mission are to understand the interior structure and evolution of stars through variability, pulsations and asteroseismology and to study and measure fundamental properties of extrasolar planets through transits and star-planet interactions.

MOST (Microvariability and Oscillations of Stars) was launched June 30, 2003 14:15 UTC, the satellite is still operational.  Although primary funding ended 9 September 2014 due to budget cuts operations still continues on a 'by-hire' basis.  If you wish to obtain observing time with MOST, or have inquires as to cost and availability please contact the Mission PI. 

This wiki has been created to provide documentation for a series of codes developed to extract and reduct time-series photometry based on MOST observations.  There are 6 tools provided and separate wiki's to describe the algorithms and usage.  While these codes are considered complete and mature, if you find a bug or other issue please report it.

**allMOST:** aperture and PSF extraction for subrastered FITS files for the MOST mission.

**mostfit3:** Attempts to decorrelate sky-background and flux-values.  This is a necessary step due to non-linear behaviour between incident flux and background levels.  

**mostfit4:** Does a simulateous fit to the sky-background and centroid position relative to the aperture flux for decorrelation.

**orbitremove:** Does a brute-force removal of power at the MOST orbital frequency.

**autocut:** Examines PSF-shape and flux scatter to select the best data for
analysis

**winsigclip:** Performs sigma-clipping on a pre-defined window size.