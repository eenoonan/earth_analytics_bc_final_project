## Wild Fire Impact on Mule Deer (Odocoileus hemionus) Migration in California
Erin Noonan

This repository supports the final project submission for GEOG 5463, Earth Data Analytics Bootcamp, for Fall 2026. 

### Background 
This project sought to answer the question: Did the Dixie Fire impact Mule Deer migration in northern California?

The Dixie Fire occurred in northern California in 2021. The Dixie Fire started in Butte County, California and spread to four other counties: Plumas, Shasta, Lassen, and Tehama. Active for 104 days (13 Jul - 25 Oct 2021), it was the longest burning California wildfire in recent history. The Dixie Fire burned 963,309 acres, destroyed 1311 structures, and caused one fatality. [1] The fire was started when a tree fell into active power lines. [2] The Dixie Fire is listed by California Department of Forestry and Fire Protection (CALFIRE) as the second largest and the sixteenth most destructive fire in California recorded fire history. [3] The Dixie Fire was also the first fire with suppression costs greater than $500 million ($637 million). [4] 

Deer are found throughout the state of California and as a result Mule deer are considered a “useful” study species for effects of wildfire due to their abundance and distribution across many forest ecosystems. [5] They are often highlighted as a representative species for identifying habitat and wildlife impacts and management considerations. Mule deer (_Odocoileus hemionus_) are the primary species of deer observed in California. There are several subspecies of mule deer and specifically two subspecies of mule deer found in northern California, _Odocoileus hemionus columbianus_ or Columbian black-tailed deer and _Odocoileus hemionus hemionus_ called Rocky Mountain mule deer or sometimes just mule deer. The footprint of the Dixie Fire overlaps with the same counties that encompass the habitat of the East Tehama deer herd (ETDH). The ETDH is primarily comprised of the black-tailed deer subspecies and also California's largest migratory population of deer. 

The ETDH is one of several migratory herds in California. Their winter range is in eastern Tehama and north-central Butte counties. They reside there from October to April. Their summer range is in eastern Tehama, western Plumas, northeastern Butte, northwestern Lassen, and southeastern Shasta counties. They are in residence in the summer range from May to September. Migration studies have shown fall migrations to span from late August to early November with stopovers falling mostly in September and the average migration period, including stopover time, taking 30 days. From the same study, spring migrations spanned from mid-March to late May with stopovers falling mostly in April and the average migration period taking 21 days. ETDH deer are noted to migrate longer distances than many other herds in California. The referenced study data saw migration distances averaging 69 km with specific routes ranging from 38 to 101 km. [6] 

Data collected to explore the impact of the Dixie Fire on mule deer in northern California consisted of:
* geographic boundary for the Dixie Fire [7],
* geographic boundaries for the California counties encompassing the fire and the adjacent counties [9,10],
* mule deer observations from the Global Biodiversity Information Facility (GBIF) [8], and
* Normalized Difference Vegetation Index (NDVI) data [11]

### Approach
All data download, manipulation, analysis and interpretation was completed in a jupyter notebook posted in this repository in the notebooks folder. The file generates many images, some of which are very large and thus have not been saved to the notebook or posted to the repository's images folder. A pdf version of the notebook has been included in the notebook folder to demonstrate that the images were able to be successfully generated when running on a local machine. 

A write up of this effort has been posted to an [online portfolio](https://eenoonan.github.io/earth-sci-portfolio/fall_final_project.html) for the projects completed for the Earth Analytics class.


### References
1. California Department of Forestry and Fire Protection. (n.d.). Dixie Fire. Retrieved 11 2026, from California Department of Forestry and Fire Protection: https://www.fire.ca.gov/incidents/2021/7/13/dixie-fire
2. California Public Utilities Commission. (2023). Incident Number W20210713-01. Incident Investigation Report, Wildfire Safety and Enforcement Division, Safety and Enforcement Division. Retrieved 11 22, 2026, from https://www.cpuc.ca.gov/-/media/cpuc-website/divisions/safety-and-enforcement-division/investigations-wildfires/dixie-fire-investigation-report.pdf
3. California Department of Forestry and Fire Protection. (2026, 11 23). Statistics. Retrieved 11 2026, from California Department of Forestry and Fire Protection: https://www.fire.ca.gov/our-impact/statistics
4. Taylor, A. H., Harris, L. B., & Skinner, C. N. (2022). Severity patterns of the 2021 Dixie Fire exemplify the need to increase low-severity fire treatments in California's forests. Environmental Research Letters, 17. doi:10.1088/1748-9326/ac7735
5. White, C. Q., Bush, J. P., & Sacks, B. N. (2023). Deer dietary responses to wildfire: Optimal foraging, individual specialization, or opportunism? Molecular Ecology. doi:10.1111/mec.17185
6. Hill, S. C., & Figura, P. J. (2020). Migration and Seasonal Ranges of the Eastern Tehama deer herd in Northern California. California Fish and Wildlife, 106(2), 170-185.
7. California Department of Forestry and Fire Protection. (2025, 5). Historical Wildland Fire Perimeters: California Fire Perimeters (all). Retrieved from California State Geoportal: https://gis.data.ca.gov/datasets/CALFIRE-Forestry::california-fire-perimeters-all/about
8. GBIF.org (8 November 2026) GBIF Occurrence Download https://doi.org/10.15468/dl.r5rwbd 
9. OpenStreetMap contributors. (2026). OpenStreetMap database [Data sets for California, Nevada, and their counties pulled using OSMnx library in 2026-11]. OpenStreetMap Foundation. Available under the Open Data Commons Open Database License (ODbL) at https://www.openstreetmap.org
10.  Boeing, G. (2025). Modeling and Analyzing Urban Networks and Amenities with OSMnx. Geographical Analysis, 57(4), 567–577. doi.org
11. AppEEARS Team. (2026). Application for Extracting and Exploring Analysis Ready Samples (AppEEARS). Ver. 3.137. NASA EOSDIS Land Processes Distributed Active Archive Center (LP DAAC), USGS/Earth Resources Observation and Science (EROS) Center, Sioux Falls, South Dakota, USA. Accessed November 14, 2026. https://appeears.earthdatacloud.nasa.gov
