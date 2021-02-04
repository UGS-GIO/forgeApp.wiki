

**Geologic layers map service** (ArcGIS Server -the geology is cached and the database is registered with the Server):
https://webmaps.geology.utah.gov/arcgis/rest/services/Energy_Mineral/ForgeGeology_SDE/MapServer

tiles: https://webmaps.geology.utah.gov/arcgis/rest/services/Energy_Mineral/ForgeGeology_SDE/MapServer
projection information: WGS84 

* For popups and the table - a blank symbology layer of the geologic units
https://www.google.com/url?q=https://services.arcgis.com/ZzrwjTRez6FJiOq4/arcgis/rest/services/FORGE_GeoUnits_Blank/FeatureServer/0&sa=D&source=hangouts&ust=1592405394864000&usg=AFQjCNEaRQS4AOzoW9yGFcY6qr7xZGUaFQ  
projection information: WGS84 

* For popups - a blank symbology layer of the qfaults
https://services.arcgis.com/ZzrwjTRez6FJiOq4/arcgis/rest/services/FORGE_Faults_Blank_WGS_View/FeatureServer

**Forge layers feature service**:
https://services.arcgis.com/ZzrwjTRez6FJiOq4/arcgis/rest/services/FORGE_WebmapSDE_View/FeatureServer (Public view)
projection information: WGS84 

**FORGE subsurface bedrock** (10 m raster built from bedrock points) and the multipatch scene of the bedrock: 
https://tiles.arcgis.com/tiles/ZzrwjTRez6FJiOq4/arcgis/rest/services/ForgeRasterFromTin/ImageServer
https://services.arcgis.com/ZzrwjTRez6FJiOq4/arcgis/rest/services/Bedrock_1mExtrusion/SceneServer (TIN extruded multipatch)
https://services.arcgis.com/ZzrwjTRez6FJiOq4/arcgis/rest/services/Extrusion_SubsurfaceOnly/SceneServer (Subsurface extrusion only - surface geology erased - this is the one used in the app)

**Milford Valley Subsurface Bedrock**

scene service https://services.arcgis.com/ZzrwjTRez6FJiOq4/arcgis/rest/services/p2extrude/SceneServer

elevation layer https://tiles.arcgis.com/tiles/ZzrwjTRez6FJiOq4/arcgis/rest/services/p2raster/ImageServer

image service https://webmaps.geology.utah.gov/arcgis/rest/services/Energy_Mineral/Bouger_Gravity_Anomaly/ImageServer 

**3D underground wells**

Infratructure: https://services.arcgis.com/ZzrwjTRez6FJiOq4/arcgis/rest/services/Infrastructure_Wells_3d_drop25m/SceneServer : https://services.arcgis.com/ZzrwjTRez6FJiOq4/arcgis/rest/services/FORGE_WebmapSDE_View/FeatureServer/4

Shallow thermal wells: https://services.arcgis.com/ZzrwjTRez6FJiOq4/arcgis/rest/services/Thermal_Shallow_Wells_25mDrop/SceneServer : https://services.arcgis.com/ZzrwjTRez6FJiOq4/ArcGIS/rest/services/FORGE_WebmapSDE_View/FeatureServer/17

Intermediate thermal wells: https://services.arcgis.com/ZzrwjTRez6FJiOq4/arcgis/rest/services/Thermal_Intermediate_Wells_25mDrop/SceneServer/0: https://services.arcgis.com/ZzrwjTRez6FJiOq4/ArcGIS/rest/services/FORGE_WebmapSDE_View/FeatureServer/18

Deep thermal wells: https://services.arcgis.com/ZzrwjTRez6FJiOq4/arcgis/rest/services/Thermal_Deep_Wells_25mDrop/SceneServer : 
https://services.arcgis.com/ZzrwjTRez6FJiOq4/ArcGIS/rest/services/FORGE_WebmapSDE_View/FeatureServer/19

Deviated well: https://services.arcgis.com/ZzrwjTRez6FJiOq4/arcgis/rest/services/Deviated_Well/SceneServer 👍 https://services.arcgis.com/ZzrwjTRez6FJiOq4/arcgis/rest/services/Deviated_Well/FeatureServer

**Bouger Gravity**
https://tiles.arcgis.com/tiles/ZzrwjTRez6FJiOq4/arcgis/rest/services/FORGE_Bouger_Tile/MapServer
https://services.arcgis.com/ZzrwjTRez6FJiOq4/arcgis/rest/services/FORGE_WebmapSDE_View/FeatureServer/22

(this one is deprecated) https://webmaps.geology.utah.gov/arcgis/rest/services/Energy_Mineral/Bouger_Gravity_Anomaly/ImageServer

