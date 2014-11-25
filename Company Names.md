## Filtering with RegExr

#### Names ending with a comma or period

````
\.$|\,$
````

## Transforming with GREL

#### Names ending with a comma or period

````
value.replace(/(\.,$|\.$|\,$)/, '')
````

### ARC

````
value.replace(' Architectural And Interior Design', '').replace(' Architecture + Interiors', '').replace(' Architecture and Interiors', '').replace(' Architecture & Interiors', '').replace(' Architecture / Planning', '').replace(' Architects & Planners', '').replace(' Architecture & Planning', '').replace(' & Architecture', '').replace(' Assoc., Architects', ' Associates').replace(' AIA - Architect', '').replace(' Architecture + Design', '').replace('Architecture & Design', '').replace(' architecture & design', '').replace(', Architectural Design', '').replace(', architectural design', '').replace(', Architects & Builders', '').replace(' Architects & Engineering', '').replace(' Architects+Engineers' , '').replace(' Residential Architecture', ' Architecture').replace(' Architects & Interior Designers', '').replace(' architecture and interiors', '').replace(' Architects / Interior Designers', '').replace(' Architecture/Interior Design', '').replace(' - Architects Interiors', '').replace(' Architects & Land Planners', '').replace(' Architecture And Design', '').replace(' Architects Planners', ' Architects').replace(' Architect and Landscape Architect','').replace(', architect.', '').replace(', architect', '').replace(', Architect', '').replace(' Architects & Assoc', ' Architects').replace(' Architecture Design', ' Architecture').replace(' Architects and Associates', ' Architects').replace(' Architect & Associates', ' Architect').replace(' architecture and planning', ' Architecture').replace(' Architecture + Sustainability', ' Architecture').replace(' Architects & Engineering','').replace(' Architects & Engineers','').replace(' & Associated Architects',' Associates').replace(' Planning Interiors',' Interiors').replace(' Architects & Design Consultants', '').replace(' Architectural Services Limited', ' Architecture').replace(' Architectural Design', ' Architects').replace(' Architecture+Design', ' Architecture').replace(' Architecture and Interior Design',' Architecture').replace(' Engineering and Design','Design').replace(' Architecture Interior Design',' Architecture').replace(' Architectural Design',' Architecture').replace(' Architect & Assoc P.A',' Architect').replace(' Architect & Planner','').replace(' Architectural Group', '').replace(' Architect/Planner',' Architect').replace(' Architect and Associates',' Architects').replace(', A.I.A','').replace(' Architecture and Design',' Architecture').replace(', CEcD - Architect',' Architect').replace(', Arch. & Assocs','').replace(' architecture and design',' Architecture').replace(' Architecture and Planning',' Architecture').replace(' Architectural Practice',' Architecture').replace(' Architects & Engineer', ' Architects').replace(' P.C','').replace(' P.A','')

````

### INC
````
value.replace(' Co. Inc.', '').replace(', Inc.','').replace(', Inc.','').replace('INC.','').replace( ' Inc.', '').replace('inc.','').replace(', Inc','')
````

### LTD
````
value.replace(' Ltd.,', '').replace(', Ltd.', '').replace(' Ltd.', '').replace(' Ltd', '').replace('ltd', '')
````

### LLC 
````
value.replace(', Llc', '').replace(', LLC', '').replace('LLC', '').replace(' Llc', '').replace(', llc','')
````

### PVT

````
value.replace('Pvt Ltd', '').replace(' pvt ltd', '').replace(' pvt.ltd', '').replace(' Pvt.','').replace(' Pvt.','').replace(' pvt ltd','').replace(' Pvt', '')
````

### Other
````
value.replace(' Pllc', '').replace(', SA','').replace(', SA de CV','').replace(' Co., Ltd.', '')
.replace(' Manufacturing, Inc.', '').replace(' Equipment Co. Inc.', '').replace(' and Org. Ltd. Comp.', '').replace(', PC','').replace(', Llp','')
````

Note: Be careful when using the below - will truncate words like 'incorporated', 'corporation', 'community', 'consultant' etc.
````
value..replace(',Inc','').replace(', INC', '').replace(' Inc','').replace(' inc','')
````
````
value.replace(' Co', '').replace(' Co', '').replace(' CO', '')
````
