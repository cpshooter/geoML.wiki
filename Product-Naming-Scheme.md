Product Naming Scheme - EDR, DDR, and TRDR:

The file naming convention for EDR, DDR, and TRDR products is as follows.

(ClassType)(ObsID)_(Counter)_ (Activity)(SensorID)_(Filetype)(version).(Ext) where:

 Class Type =
 * FRT (Full Resolution Targeted Observation)
 * HRL (Half Resolution Long Targeted Observation)
 * HRS (Half Resolution Short Targeted Observation)
 * ASE (Atmospheric Survey EPF)
 * MSS (Multispectral Survey, lossy compressed)
 * MSP (Multispectral Survey, losslessly compressed)
 * MSW (Multispectral Window)
 * CAL (Radiometric Calibration)
 * FFC (Flat Field Calibration)
 * ICL (Calibration source intercalibration)
 * STO (Star Observation)
 * FUN (Functional test)
 * UNK (no valid EDRs within observation that indicate class type)
 
ObsID = nnnnnnnn, - Observation ID, unique for the whole CRISM mission, expressed as a hexadecimal number
 Counter= nn, a monotonically increasing ordinal counter of EDRs from one Observation ID, expressed as a hexadecimal number
 Activity = for an EDR, type of observation, e.g.
 BI### – Bias measurements / Macro#
 DF### – Dark field measurements / Macro#
 LP### – Lamp measurements / Macro #
 SP### – Sphere measurements / Macro #
 SC### – Scene measurements / Macro #
 T1### – Focal plane electronics test pattern 1 / Macro #
 T2### – Focal plane electronics test pattern 2 / Macro #
 T3### – Focal plane electronics test pattern 3 / Macro #
 T4### – Focal plane electronics test pattern 4 / Macro #
 T5### – Focal plane electronics test pattern 5 / Macro #
 T6### – Focal plane electronics test pattern 6 / Macro #
 T7### – Focal plane electronics test pattern 7 / Macro #
 UN### – Instrument configuration does not match macro library / Macro #
for a TRDR, type of product, e.g.
 RA### – Radiance / Macro#
 SU### – Summary Products / Macro #
 IF### – I/F / Macro #
 AL### – Lambert albedo / Macro #
for a DDR, type of product, e.g.
 DE### – Derived product / Macro#
 Sensor ID = S or L (or J=joint for an MTRDR)
 Filetype = EDR, DDR, or "TRR" for TRDR, "RTR" for resampled TRDR
 Version = 0, 1,...,9, a, ..., z Ext = IMG or TAB
 
Product Naming Scheme - MRDR: 
The file naming convention for MRDR products is as follows. 
 (Tile)_(ProductType)(Subtype)_ (CLat)(Hemisphere) (CLon)_(Resolution)_version.(Ext) where:
 Tile = Tnnnn, tile number with tile 0000 at the south pole, increasing sprialing northward
 Product Type = "MRR" for MRDR
 Subtype of product, e.g.
 IF - I/F
 AL - Lambert albedo
 SU - Summary Products
 DE - Derived Products for I/F
 DL - Derived Products for Lambert albedo
 SP - List of observation IDs and SPICE metakernels
 WV - List of wavelengths and wavelength ranges of radiance and I/F images
 CLat = nn, Planetocentric latitude of tile center
 Hemisphere = #, N or S for north or south latitude
 CLon = nnn, East longitude of tile center
 Resolution = nnnn, in map-projected pixels per degree, e.g. 256 pixels per degree
 version = 0, 1,..., 9, a,..., z
 Ext = IMG or TAB
 
 
Other Product File Name Scheme -Please see the CRISM SIS for information about other product naming schemes.  (MRDR Product (pdf), TRDR Product (pdf), EDR/CDR Product (pdf), DDR Product (pdf), LDR Product (pdf))
 
Product Id Scheme - EDR, DDR, and TRDR
Each CRISM data product of these types will also have a product ID that is unique within its data set. The product ID scheme for CRISM EDR, DDR, and TRDR products is as follows (see file naming convention for allowable values for each field):
 CCCNNNNNNNN_XX_AAAAAS_TTTV
 
Where:
 CCC = Class Type
 NNNNNNNN = Observation ID as a hexadecimal number
 XX = Counter within this observation
 AAAAA = Activity Type S = Sensor ID
 TTT = Product Type (EDR, DDR, "TRR" for TRDR, "RTR" for resampled TRDR)
 V = Product version number
 
Product Id Scheme - MRDR The product ID scheme for the CRISM MRDRs is as follows: 
 TNNNN_TTTSS_XXDYYY_RRRR_V
 TNNNN = Tile number
 TTT = Product Type ("MRR" for MRDR)
 SS = Product subtype, i.e., IF, AL, SU, DE, DL, SP, or WV
 XX = Planetocentric latitude of tile center
 D = N or S for north or south latitude
 YYY = East longitude of tile center
 RRRR = Map resolution in pixels per degree, e.g. 0256 or 2048
 V = Product version number
 
Other Product Id Schemes - Please see the CRISM SIS   (MRDR Product (pdf), TRDR Product (pdf), EDR/CDR Product (pdf), DDR Product (pdf), LDR Product (pdf)) for information about other product id schemes.