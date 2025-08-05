This folder contains data and R scripts needed to reproduce the results in the paper:

Worsley et al., Gut microbiome communities demonstrate fine-scale spatial variation in a closed, island bird population, ISME Communications, 2025


All variable names in these data should be self-explanatory, but please don't hesitate to send an email to the corresponding author if anything is unclear.


Files included:

### Scripts ###

#SampleProcessing.R
This R script contains the code necessary to reproduce all initial pre-processing steps using outputs from QIIMEII (e.g. decontamination, sample filtering, extraction repeatability tests). The outputs from this code (Filtered ASV, taxonomy and metadata files) are used in all downstream analysis.
Note that this uses the entire warbler gut microbiome dataset and will be further filtered to only include samples from birds inhabiting Cousin Island with island location information.

#WithinCousinAnalysis.R
This R script contains the code necessary to reproduce spatial analyses of gut microbiome variation on Cousin island. It uses the filtered ASV, taxonomy and metadata files generated in SampleProcessing.R


### Data ###

# ASV_table.csv
This file contains the raw abundances of Amplicon Sequence Variants (ASV) inferred for each faecal sample using QIIMEII. This ASV table is used to generate phyloseq objects.  

# Taxonomy.csv
This file contains the taxonomy of ASVs in ASV_table.csv (classified using SILVA 138). It was generated as part of the QIIMEII pipeline. This file is used to generate phyloseq objects.

#tree.nwk
ASV rooted tree file generated as part of the QIIMEII pipeline.

# MetadataAll.csv
This file contains the sample metadata. Columns correspond to:

sample.id = Unique identifier for each faecal sample
BirdID = Unique identifier for each bird
TubeNumber = Tube number for each faecal sample given at the time of sampling
OriginalTubeNumberUnique = Unique tube number for sequenced faecal samples- (suffix "R" means a repeat extraction of the same sample was sequenced, suffix "b" refers to the second time a sample was sequenced to assess repeatability within and across sequencing runs, suffix "PRO" refers to a repeat extraction of the same sample with the PRO version of the Qiagen DNeasy PowerSoil kit- note that PRO extractions are for a pilot study and not used in this analysis)
FieldPeriodID = Unique identifier for the field period sample was taken in (164 = major17 Cousin, 166= minor18 Cousin, 167= major18 Cousin, 169=minor19 on Cousine, 171= minor19 Cousin, 173= major19 Cousin, 174= minor20 Cousin, 175 and 176= major21 Cousin, 177=minor22 Cousin, 178=major22, 179= major22 on Denis, 183= major22 on Fregate, 187= major 2023 on Aride)
Season= Major or minor breeding season
SequencingRun= sequencing run for that sample
CatchID = Unique identifier for catch
OccasionID = Unique identifier for data associated with catch
BTO = Unique BTO ring number for each Bird
FieldRing = Unique colour ring combination for each Bird
CatchTerritoryID = Territory ID where bird was caught/sampled (note not necessarily breed group territory).
SampleDate = date faecal sample taken
SampleYear = year faecal sample taken (2017-2023)
FreezerDate = date samples were frozen at -80 degrees C.
TimeAt4Degrees = number of days faecal sample stored at 4 degrees C prior to freezing.
SampleType = Sample type (Control or Faecal)
SampleType4way = Sample type in further detail. Collection control; Extraction control (blank swab) or PCR negative (water control in PCR); Positive control (mock community); Faecal sample.
KitLot = kit lot number used for extractig faecal sample
ExtractionDate = date of DNA extraction from faecal sample
Qubit = Concentration (ng/μl) of DNA extracted from sample
Island = island from which sample was derived (CN= Cousin, AR= Aride, FR= Fregate, CE= Cousine, DS= Denis)
SexEstimate = sex of bird (1= male, 0= female)
SampleTime = time of day bird was caught/sampled
MinutesSinceSunrise = time bird was caught as minutes since sunrise (06:00 am)
AgeYears= age in years (calculated using hatch/fledge date for majority of individuals)
Ageclass = ageclass of bird (FL= fledgling, OFL= old fledgling, SA= Sub-adult, A= adults)- microbiome mature in OFL onwards
Eyecolour= eyecolour of bird (G= grey, LB= light brown, RB= red brown)
BreedTerritoryNumber = Unique territory number for the breed group of focal individual
BreedTerritoryID = Unique territory ID for the breed group of focal individual
BreedGroupID = Unique ID for the breed group of focal individual
IslandLocation = if breed territory situated on exposed coast, sheltered coast, or inland
DistanceToWater = distance to standing water (calculated in ArcGIS as distance from water edge to breed territory centroid)
TerrConnectivity= territory connectivity defined as the number of territories sharing a physical border with each individual territory
TerrDensity = number of territories within a 50 m radius of each territory
Longitude = longitude of breed territory
Latitude= latitude of breed territory


# FilteredASVTable.csv
A filtered ASV table generated using the SampleProcessing.R script (following decontam etc...) which is used in all downstream analysis

# FilteredTaxonomyTable.csv
A filtered taxonomy table generated using the SampleProcessing.R script (following decontam etc...) which is used in all downstream analysis

# FilteredMetadata.csv
A filtered metadata table generated using the SampleProcessing.R script (following decontam etc...) which is used in all downstream analysis

# CatchDuplicatesSorted.csv
A csv file defining which sample to keep in analyses when there are duplicate samples from the same catch (decision made based on sample source). File is used in CrossIslandAnalysis script to filter catch duplicates to avoid pseudoreplication.

# GenotypesGM.txt
A test file containing genotype data derived from 30 microsatellite loci- used for calculating pairwise relatedness

# CN175_map.shp; CN175_map.shx; CN175_map.qmd; CN175_map.prj; CN175_map.dbf; CN175_map.cpg
Shape file (and associated files) showing warbler territory map for major season of 2021 (field period 175) - used as a base layer for plotting