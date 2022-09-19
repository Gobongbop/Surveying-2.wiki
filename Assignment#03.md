# Assignment#03
## 1. 과제
> R과 RStudio 다운받아서 설치하고  
> London Borough 자료와 fly tipping 자료를 결합하여 geopackage에 담기  
> 교재에 나오는 모든 중간 과정 따라해보기 (plot해보기나 summary보기 등)  

## 2. 결과물
![image](https://user-images.githubusercontent.com/112858519/190443478-dc188483-d883-4400-acce-924666a6a3ca.png)

<details>
<summary> 과정 사진& 스크립트 펼치기</summary> 

## 3.  따라해보기 (사진자료)  

<div markdown="1"> 
 
* ## Load data  

![image](https://user-images.githubusercontent.com/112858519/190440495-100bbd9a-f377-4371-b244-1c34beca69b9.png)  

![image](https://user-images.githubusercontent.com/112858519/190440583-7f1a379a-0c40-4082-ba8b-957d44dd5410.png)  

![image](https://user-images.githubusercontent.com/112858519/190440749-906e8b6c-539f-4272-90e0-6cf2a628a037.png)

![image](https://user-images.githubusercontent.com/112858519/190440823-5f537b1f-cf6d-49b8-a93f-55a326ad990a.png)  

![image](https://user-images.githubusercontent.com/112858519/190441010-5bc272c7-cba8-4dce-a62c-53c381e3d76c.png)

![image](https://user-images.githubusercontent.com/112858519/190441194-88a8414c-33bf-4c84-a4e6-67b6db7c8e15.png)

* ## Export data

![image](https://user-images.githubusercontent.com/112858519/190441217-3e68ea64-f9fd-45fd-a09c-6f24e8ab51d5.png)

![image](https://user-images.githubusercontent.com/112858519/190441235-3146d865-45e5-4a28-8752-a7a360dada00.png)

## 4. 스크립트
~~~
library(sf)
library(tmap) 
library(tmaptools)
library(RSQLite)
library(tidyverse)


shape <- st_read(
  "C:/Users/pjh95/Documents/wk1/statistical-gis-boundaries-london/statistical-gis-boundaries-london/ESRI/London_Borough_Excluding_MHW.shp")

mycsv <- read_csv("C:/Users/pjh95/Documents/wk1/fly-tipping-borough.csv", skip = 1)  

shape <- shape%>%
  merge(.,
        mycsv,
        by.x="GSS_CODE", 
        by.y="row lables")

tmap_mode("plot")

qtm(shape, fill = "2011-12")

shape %>%
  st_write(.,"C:/Users/pjh95/Documents/wk1/London_boroughs_fly_tipping.gpkg",
           "london_boroughs_fly_tipping",
           delete_layer=TRUE)

con <- dbConnect(RSQLite::SQLite(),dbname="C:/Users/pjh95/Documents/wk1/London_boroughs_fly_tipping.gpkg",
                 "london_boroughs_fly_tipping")

con %>%
  dbListTables()

con %>%
  dbWriteTable(.,
               "original_csv",
               mycsv,
               overwrite=TRUE)

con %>% 
  dbDisconnect()
~~~