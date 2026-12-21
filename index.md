{% raw %}
<style>
.maps-row {
  display: flex;
  flex-wrap: wrap;
  gap: 15px;
  justify-content: center;
  margin-top: 20px;
}

.maps-row div {
  max-width: 150px;      
  text-align: center;
  flex: 1 1 150px;       
  display: flex;
  flex-direction: column;
  align-items: center;
}

.maps-row img {
  width: 100%;           
  height: auto;
  border: 1px solid #ddd;
  border-radius: 5px;
  box-shadow: 0 2px 5px rgba(0,0,0,0.2);
  margin-bottom: 8px;
  cursor: pointer;
}

.maps-row p {
  text-align: left;        /* change from justify to left */
  width: 100%;             
  font-size: 0.85rem;      
  line-height: 1.3;        
  margin: 5px 0 0 0;       
}
</style>
{% endraw %}

# Welcome to My Portfolio

## About Me

I am Mudasirullah Stanikzai, a GIS and Geospatial Data Professional with over five years of combined experience in geospatial analysis, Earth sciences, scientific research, and applied data analytics.

My expertise includes GIS, remote sensing, spatial data management, cartography, geospatial data science, and workflow automation. I leverage geospatial technologies and programming to transform complex datasets into meaningful insights and practical solutions.

I hold a Master's degree in Earth Resource Science, a Graduate Certificate in CyberGIS and Geospatial Data Science from the University of Illinois Urbana-Champaign.

This portfolio showcases selected personal and academic projects in GIS, cartography, remote sensing, spatial analysis, and geospatial data science.  
These projects represent only a portion of my technical experience and interests. To learn more about my work or discuss potential opportunities, please reach out through the **Contact** section.

<br>




## Certifications & Professional Credentials

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 20px; margin: 25px 0;">

  <!-- University of Illinois Credential -->
  <div style="border: 1px solid #ddd; border-radius: 8px; padding: 20px; text-align: center;">

    <a href="https://www.credential.net/072e03fa-72bb-4a76-917b-73c9ec5a9470" target="_blank" rel="noopener noreferrer">
      <img src="./assets/img/uiuc-certificate.png"
           alt="CyberGIS and Geospatial Data Science Graduate Certificate"
           style="width: 120px; height: 120px; object-fit: contain;">
    </a>

    <h3>Graduate Certificate in CyberGIS and Geospatial Data Science</h3>

    <p>University of Illinois Urbana-Champaign</p>

    <p>Issued: 2026</p>

    <a href="https://www.credential.net/072e03fa-72bb-4a76-917b-73c9ec5a9470" target="_blank" rel="noopener noreferrer">
      Verify Credential ↗
    </a>

  </div>

  <!-- USGIF Credential -->
  <div style="border: 1px solid #ddd; border-radius: 8px; padding: 20px; text-align: center;">

    <a href="https://bcert.me/szy1zh28x" target="_blank" rel="noopener noreferrer">
      <img src="./assets/img/usgif-gcc.png"
           alt="USGIF GEOINT Collegiate Certificate"
           style="width: 120px; height: 120px; object-fit: contain;">
    </a>

    <h3>GEOINT Collegiate Certificate (GCC)</h3>

    <p>United States Geospatial Intelligence Foundation (USGIF)</p>

    <p>Issued: October 2026</p>

    <a href="https://bcert.me/szy1zh28x" target="_blank" rel="noopener noreferrer">
      Verify Credential ↗
    </a>

  </div>

</div>

---




## GIS Projects
### 1. Cartography and Static Maps


<div class="maps-row">

  <!-- Map 1 -->
  <div class="map-item">
    <a href="assets/img/Kentucky_Static_Map.jpg" class="glightbox" data-title="Kentucky Static Map">
      <img src="assets/img/Kentucky_Static_Map.jpg" alt="Kentucky Static Map" class="map-thumb">  
    </a>
    <p>
     This static map of Kentucky highlights major geographic and infrastructural features,
including parks, highways, urban areas, and selected cities. Designed in ArcGIS Pro
using U.S. Census and ArcGIS Online data.

    </p>
  </div>

  <!-- Map 2 -->
  <div class="map-item">
    <a href="assets/img/Indianapolis_Drainage_Map.jpg" class="glightbox" data-title="Indianapolis Soil Drainage Map">
      <img src="assets/img/Indianapolis_Drainage_Map.jpg" alt="Indianapolis Soil Drainage Map" class="map-thumb">
    </a>
    <p>
    This map illustrates soil drainage classes across the Indianapolis region using SSURGO data from the USDA NRCS. By joining spatial and tabular datasets, soils were categorized into different classes  The map supports applications in urban planning, stormwater management, and environmental analysis.
    </p>
  </div>

  <!-- Map 3 -->
  <div class="map-item">
    <a href="assets/img/I-65_Linear_Referencing_Map.jpg" class="glightbox" data-title="I-65 Linear Referencing Map">
      <img src="assets/img/I-65_Linear_Referencing_Map.jpg" alt="I-65 Linear Referencing Map" class="map-thumb">
    </a>
    <p>
      This map demonstrates linear referencing along I-65 highway using M-value based stationing. Station markers were customized using Arcade expressions. 
    </p>
  </div>

</div>

<!-- Featured Map (larger) -->
<div style="text-align: center; margin-top: 40px;">
  <a href="assets/img/Power_Generation_Asia.jpg" class="glightbox" data-title="Appalachia Landform and Terrain Map">
    <img src="assets/img/Power_Generation_Asia.jpg" 
         alt="Appalachia Landform and Terrain Map" 
         style="width: 80%; max-width: 800px; border: 1px solid #ddd; border-radius: 8px; box-shadow: 0 2px 6px rgba(0,0,0,0.3);">
  </a>
  <p style="text-align: left; max-width: 800px; margin: 10px auto 0; font-size: 0.9rem; line-height: 1.4;">
    This map compares how different classification methods such as Natural Breaks, Quantile, Equal Interval, and Unclassed Colors
    affect the story of the estimated power generation per plant in part of Asia. The  same  data is visvualized four ways
    to show how classification can shape the sory a map tells. This map was made using data from the Global Power Plant Database.
    Data was cleaned using python. Both raw and cleaned data is available on the repository page. 
    

  </p>
</div>


<br>
### Web and Interactive Maps

#### 1. Ohio River NH₃-N Concentrations (1976–2024)

This interactive web map visualizes the spatial distribution and temporal variation of annual mean ammonia-nitrogen (NH₃-N) concentrations (mg/L) across the Ohio River and its tributaries from 1976 to 2024.

The project integrates Python-based data cleaning, statistical aggregation, geospatial data management, temporal analysis, and web GIS publishing. A total of 9,671 quantified measurements were aggregated into 1,496 annual station-level records across 51 monitoring stations.

The interactive map features annual time-lapse animation, standardized graduated-color symbology, and customized pop-ups displaying annual mean, minimum, maximum, standard deviation, and sample count.

**Skills:** Python, pandas, ArcGIS Pro, ArcGIS Online, geodatabase management, statistical analysis, temporal GIS, cartography, data QA/QC, and interactive web mapping.

**Data Limitation:** Annual statistics exclude measurements below laboratory reporting limits. Results should therefore be interpreted considering sampling frequency and the exclusion of nondetects.

<script type="module" src="https://js.arcgis.com/5.2/embeddable-components/"></script>

<arcgis-embedded-map
  style="display:block; height:600px; width:100%; max-width:100%;"
  item-id="6febf67dcacc4ba382dc04fad7b7e48f"
  theme="dark"
  time-bar-enabled
  legend-enabled
  center="-84.74866282650967,38.638907093261054"
  scale="4622324.434309"
  portal-url="https://stanikzai-geo.maps.arcgis.com">
</arcgis-embedded-map>

<br>


#### 2. Ohio River Water Quality Analytics Dashboard (1976–2024)

An interactive geospatial analytics dashboard analyzing 9,671 quantified ammonia-nitrogen measurements across 51 monitoring stations and 17 rivers between 1976 and 2024.

The dashboard integrates spatial visualization, dynamic statistical indicators, historical concentration trends, sampling frequency analysis, river comparisons, and interactive river, station, and year filters.

**Skills:** ArcGIS Pro, ArcGIS Online, ArcGIS Dashboards.

[Open Interactive Dashboard in Full Screen](https://www.arcgis.com/apps/dashboards/d91cdad9ce56458fad078ee70f028f21)

<iframe
  src="https://www.arcgis.com/apps/dashboards/d91cdad9ce56458fad078ee70f028f21"
  width="100%"
  height="750"
  style="border: none; border-radius: 6px;"
  loading="lazy"
  title="Ohio River Water Quality Analytics Dashboard"
  allowfullscreen>
</iframe>


<br>
## Contact
- 📩 Email: [mudasir2.stanikzai@gmail.com](mailto:mudasir2.stanikzai@gmail.com)  
- 🔗 LinkedIn: [linkedin.com/in/mudasir-stanikzai](https://linkedin.com/in/mudasir-stanikzai)  
- 🐙 GitHub: [github.com/mudasir-st](https://github.com/mudasir-st/portfolio) 

