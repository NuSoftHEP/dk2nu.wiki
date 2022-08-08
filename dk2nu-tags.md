### v01_00_00 (svn rev r78)

Initial release <br>
dk2nu.h = DK2NUVER 8 <br>
dkmeta.h = DKMETAVER 6 <br>

### v01_01_00 (svn rev r81)

change ROOT Branch split level 1 → 99 in scripts/examples/test_fill_dk2nu.C <br>
add dummyloc arg so the ordering of args matches convert_flugg.C <br>

### v01_01_02 (svn rev r89)

changes to locations.txt <br>
small changes to README and formatting <br>

### v01_01_03 (svn rev r93)

change to LBNE NearDet, NOvA NearDet locations <br>

### v01_02_00 (svn rev r107)

dk2nu.h = DK2NUVER 8 → 10 <br>
addition of parIndex variable (retaining pprodpxyz) <br>
major adjustments supporting GENIE R-2_9_0 and beyond (but still compatible with R-2_8_6) <br>
GFluxDriverFactory registration <br>
GFluxExposureI interface <br>
GFluxFileConfigI interface <br>
support for alt XML file via $GDK2NUFLUXXML <br>
more adjustments to LBNE NearDet (45900 → 57400) <br>
support for filling ancestor info from FLUGG/FLUKA files <br>

### v01_03_00 (svn rev r110)

updates to NOvA entries in etc/NuMIlocations.txt <br>
changes for GENIE R-2_10_4 <br>
should be compatible w/ R-2_8_6 <br>
but may not be with R-2_9_0 to R-2_10_2 <br>

### v01_04_00 (svn rev r112)

allow GENIE R-2_10_4+ gevgen_fnal to record flux info in ghep.root file <br>

### v01_04_01 (svn rev r114)

improved ROOT6 dictionary generation <br>

### v01_05_00 (svn rev r122)

yet another stab at ROOT6 dictionary generation <br>
control of weight bumping <br>
call out if fNuFluxTree has no files" <br>

### v01_05_01 (svn rev r127)

much revision of CMakeLists.txt <br>
this time ROOT6 dictionaries are really right <br>
no fooling; really ... thorough testing honest <br>

### v01_06_00 (svn rev r131)

allow separate builds for tree & genie sub parts <br>
this allows nutools to depend on GENIE but nusimdata to only depend on dk2nu/tree <br>
use -inlineInputHeader for dictionary generation w/ ROOT 6 <br>

### v01_06_01 (svn rev r133)

use -inlineInputHeader for dictionary generation w/ ROOT 6 for genie lib as well as tree (data) <br>

### v01_07_00 (svn rev r135)

adjustments on genie side to allow builds w/ old GENIE and new reorganized GENIE R-3_X_Y <br>
CMakeList.txt file determines GENIE version, optionally sets -DGENIE_PRE_R3 to select header paths <br>
if art is in the environment, then fully pre-link to libraries (alleviate need for Lynn's "patch") <br>

### v01_07_01 (svn rev r138)

expand dk2nu::Decay::AsString() <br>
whitespace cleanup <br>

### v01_07_02 (svn rev r140)

don't rely on "using namespace std;" for string in GDk2NuFlux <br>

### v01_08_00 (svn rev r146)

don't apply mu- decay in flight spin/polarization correction to mu- capture (wrong kinematics) <br>
update masses <br>
handle neutron decay like others <br>
remove assert() calls <br>
add enum for mu- capture (vs. mu decay in flight)  <br>

### v01_10_00 (svn rev r155)

data member for sum of nimpw^2 entries for error calculations <br>
fill NuChoice.impWgtSum2 from dk2nu.sumnimpwt2 <br>
increase version numbers for Dk2Nu and NuChoice <br>
Dk2Nu time unit in (ns), vs. User units in NuChoice (seconds) <br>


### v01_10_01

don't rely on overflow bit for determining time from proton to decay<br>
<nbsp><nbsp>  apparently incorrectly set for many files<br>
<nbsp><nbsp>  instead assume ancestor list is not truncated, or if it is at least<br>
<nbsp><nbsp>  use the time to the point where it is truncated<br>
