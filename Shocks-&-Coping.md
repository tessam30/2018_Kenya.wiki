### Shock concepts
* deep =- shocks that result in substantial loss to a household -- proxied by a proximate loss value
* widespread - frequency of a single shock across space
* cluster - bunching or grouping of certain types of shocks 
* severity - how does the household perceive the shock -- proxied by a ranking

### Dimensions in data
* type
* rank
* value loss
* type of value loss -- assets, income or both
* affected parties (hh, other hh, most hh in community, all hh in community)
* time of shock (in last 5 years) 

### Crosswalk for categorization of shocks

### Standard categories used in the past
| shock     | shock categories from survey                                |
|-----------|-------------------------------------------------------------|
| ag        | other crop damage; input price increase; death of livestock |
| conflit   | theft; robbery; violence                                    |
| disaster  | drought; flood; heavy rains; landslides; fire               |
| financial | loss of non-farm job                                        |
| foodprice | price rise of food item                                     |
| pricedown | price fall of food items                                    |
| health    | death of hh member; illness of hh member                    |
| other     | loss of house; displacement; other                          |


### Categories for Kenya 
| shock       | shock_alt | code | description                                  | frequency |
|-------------|-----------|------|----------------------------------------------|-----------|
| hazard      | hazard    | 101  | drought or floods                            | 3671      |
| ag          | ag        | 102  | crop disease or crop pests                   | 1622      |
| livestock   | ag        | 103  | livestock died                               | 2659      |
| livestock   | ag        | 104  | livestock were stolen                        | 581       |
| financial   | financial | 105  | Household business failure, non-agricultural | 903       |
| financial   | financial | 106  | Loss of salaried employment                  | 622       |
| financial   | financial | 107  | end of regular assistance                    | 281       |
| crop_price  | price     | 108  | large fall in sale prices for crops          | 592       |
| food_price  | price     | 109  | large rise in price of food                  | 2517      |
| input_price | price     | 110  | large rise in agriculture input prices       | 348       |
| water_short | hazard    | 111  | severe water shortage                        | 825       |
| demographic | health    | 112  | birth in the household                       | 254       |
| demographic | health    | 113  | death in HH head                             | 547       |
| demographic | health    | 114  | death of working member of household         | 174       |
| demographic | health    | 115  | death of other family member                 | 2542      |
| demographic | other     | 116  | break-up of the household                    | 560       |
| financial   | financial | 117  | bread winner jailed                          | 68        |
| hazard      | hazard    | 118  | fire                                         | 214       |
| conflict    | conflict  | 119  | robery/bulgary/assault                       | 751       |
| conflict    | conflict  | 120  | carjacking                                   | 12        |
| other       | other     | 121  | dwelling destroyed                           | 124       |
| other       | other     | 122  | eviction                                     | 93        |
| violence    | conflict  | 123  | ethnic clan clashes                          | 342       |
| violence    | conflict  | 124  | conflict                                     | 176       |
| health      | health    | 125  | HIV/Aids                                     | 120       |
| other       | other     | 126  | other                                        | 1599      |
| other       | other     | 127  | other                                        | 79        |

### Summary version
|shock     |shock_alt   | total_shocks|    1|    2|    3| NA  |
|:---------|:-----------|------------:|----:|----:|----:|----:|
|hazard    |hazard      |         5312| 2371| 1514|  775|  652|
|ag        |livestock   |         4846| 1810| 1430|  673|  933|
|price     |food_price  |         4782| 1219| 1298| 1123| 1142|
|health    |demographic |         4398| 2870|  647|  354|  527|
|ag        |ag          |         3070|  884|  738|  483|  965|
|financial |financial   |         2971| 1165|  709|  384|  713|
|other     |other       |         2254| 1338|  557|  209|  150|
|hazard    |water_short |         1924|  395|  430|  402|  697|
|price     |crop_price  |         1657|  290|  302|  231|  834|
|price     |input_price |         1625|  111|  237|  314|  963|
|conflict  |conflict    |         1131|  482|  281|  158|  210|
|conflict  |violence    |          863|  385|  133|  126|  219|
|other     |demographic |          696|  441|  119|   50|   86|
|health    |health      |          184|   90|   30|   22|   42|

### Frequency of shocks
![Frequency of shocks](https://user-images.githubusercontent.com/5873344/48436319-656d6900-e74c-11e8-82c6-f375329523c8.png)

![Shocks disaggregated by County](https://user-images.githubusercontent.com/5873344/48437286-e7f72800-e74e-11e8-9c41-4a2de793e5e3.png)

![How correlated are the shocks?](https://user-images.githubusercontent.com/5873344/48495493-14b64880-e7fe-11e8-94b6-aab0f44d1f8f.png)

![How correlated are shocks within a county?](https://user-images.githubusercontent.com/5873344/48507262-6ae4b500-e819-11e8-9427-e37ae213236d.png)

### What shocks are more likely to occur together?
