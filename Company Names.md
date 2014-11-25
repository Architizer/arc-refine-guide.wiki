## Filtering with RegExr

### Names ending with a comma or period

````
\.$|\,$
````

## Transforming with GREL

### Names ending with a comma or period

````
value.replace(/(\.,$|\.$|\,$)/, '')
````

### ARC

````
value.replace(' Architectural And Interior Design', '').replace(' Architecture + Interiors', '').replace(' Architecture and Interiors', '').replace(' Architecture & Interiors', '').replace(' Architecture / Planning', '').replace(' Architects & Planners', '').replace(' Architecture & Planning', '').replace(' & Architecture', '').replace(' Assoc., Architects', 'Associates').replace(' AIA - Architect', '').replace(' Architecture + Design', '').replace('Architecture & Design', '').replace(' architecture & design', '').replace(', Architectural Design', '').replace(', architectural design', '').replace(', Architects & Builders', '').replace(', architect.', '').replace(', architect', '').replace(', Architect', '').replace('Architecture.', 'Architecture')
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
