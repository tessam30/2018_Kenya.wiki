Please use the following naming conventions when conducting analysis. These have been recommended by Patrick to make the AI assembly easier. Any feedback is appreciated.  

===  
#### Kriging  
**GEODTABASE:**  
GDB Name = ETH_Kriging  
    
**DATA:**  
Variable Surface = VariableCode+YR    
Example: _HzrdShk09SE_  
Variable Surface Random Distribution Raster = VariableCode+Yr+RDR  
Example: _HzrdShk09RDR_  

**MXD:**  
Variable Map = ETH_+VariableCode+Yr
Example: _ETH_HzrdShk09_

_*All maps include data already symbolized with random distribution symbology applied to the SE surface_

===  
#### Clusters
**GEODTABASE:**  
GDB Name = ETH_Clusters    

**DATA:**  
Variable Cluster = VariableCode+AnalysisMethod+Yr   
Example: _HzrdShkLISA09_ and _HzrdShkHotSpot09_

===  
#### Geographically Weighted Regression (GWR)
**GEODTABASE:**  
GDB Name = ETH_GWR

**DATA:**  
Variable Cluster =  VariableCode+GWR+Yr     
Example: _HzrdShkGWR09_ and _HzrdShkGWR09_  
    

 