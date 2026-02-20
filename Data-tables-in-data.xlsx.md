data.xlsx is located in SASM\data\ and contains all data required to run SASM.

This page serves as a reference for the tables in data.xlsx, including their structure, variables, definitions, and data sources.

***

## 1. BIN(IN,SDP)
| 1 | 2 |
|---|---|
| Data description | National input supply parameters |
| Sets | IN = national inputs<br>SDP = supply and demand parameters: PBAR, QBAR, ELAS, MIN, MAX, INTERCEPT, SLOPE |
| Ancestor of| Dynamic sets INES and INFS.|
| Source ||
| Info | - Labor2 V-Gotaland kalk 2023. <br>- Diesel from Lst V-goltland kalk 2019. Price reduced by 1,70 kr/l for tax repayment. <br>- Plastic is include in other var cost. Only storage calculated for now. |

***

## 2. BIR(R,IR,SDP)
| 1 | 2 |
|---|---|
| Data description | Regional input supply parameters |
| Sets | R = regions<br>IR = regional inputs<br>SDP = supply and demand parameters: PBAR, QBAR, ELAS, MIN, MAX, INTERCEPT, SLOPE |
| Ancestor of | Dynamic sets IRES and IRFS |
| Source ||
| Info | - Acreage 2018, eco in proportion to schare of arable land  <br>- INCONVCOV & INCONVECOV are 0.700 + 0.500 from Other variable costs|

***

## 3. BIRF(IR,R)
| 1 | 2 |
|---|---|
| Data description |Regional supply of fixed inputs|
| Sets | IR = regional inputs<br>R = regions |
| Ancestor of | |
| Source ||
| Info | - Data from "Karta foradling o handel SASMREG.xlsx" and "Naringsinnehall livsmedel V7". <br>- Regional distribution of game meat, fish and vegetables needs to be checked.|

***

## 4. BIRI(IR,R)
| 1 | 2 |
|---|---|
| Data description | Regional prices of inputs with infinite price elasticity |
| Sets | IR = regional inputs <br> R = regions |
| Ancestor of | |
| Source ||
| Info | - Data labor V-Gotaland kalk 2023 and NPK V-Gotaland kalk 2019. |

***

## 5. BISFA(SR,IS)
| 1 | 2 |
|---|---|
| Data description | Subregional supply of fixed inputs |
| Sets | SR = subregions <br> IS = subregional inputs |
| Ancestor of | BISF(R,SR,IS) Subegional input supply parameters <br> BIS(R,SR,IS,SDP) Subregional input supply <br> Dynamic sets ISES and ISFS |
| Source | Swedish Board of Agriculture, 2020 |
| Comments|  |

***

## 6. BMR(R,PR,TRD)	Import parameters for regional products
| 1 | 2 |
|---|---|
| Data description |  |
| Sets |  |
| Ancestor of | |
| Source ||
| Info | -  <br>-  <br>-  |
Region by product by parameter.

INFO from original GAMS data table:
* Import price for grain and oilgrain is export price plus transport cost 1000 km					
* Import price for rapeseed oil is EU market price 2017-2021 from OECD.					
* Import price for cheese, butter and drymilk is EU market price 2017-2021 from OECD  plus					
* transport cost 1000 km.					
* Import price egg, beef, sheep, poutry and pork is market price 2017-2021 in Sweden. Data from					
* LRF Uppfoljning					

***

## 7. BPN(PN,SDP)	National product demand parameters
| 1 | 2 |
|---|---|
| Data description |  |
| Sets |  |
| Ancestor of | |
| Source ||
| Info | -  <br>-  <br>-  |

National products by parameter type.
Values determine the elements of dynamic sets PNED and PNFD.

### National products (PN):
| Item | Description | Unit | Comment |
|------|-------------|------|---------|
| ECOSUB | Subsidy for organic production | Mil SEK | --- |
| GACRSUB | Subsidy for organic production | Mil SEK | Basic Income Support for Sustainability (BISS) |
| FORSUB | Acreage subsidy for forage | Mil SEK |---|
| CATTLESUB  | Livestock subsidy for cattle | Mil SEK |Coupled Income Support (CIS)|
| SOWHLTSUB  | Livestock subsidy for sow health | Mil SEK |---|
| ES1 | Eco scheme 1 | Mil SEK |---|
| ES2 | Eco scheme 2 | Mil SEK |---|
| ES3 | Eco scheme 3: precision farming | Mil SEK |---|
| ES4 | Eco scheme 4: cover crops | Mil SEK |---|
| ES5 | Eco scheme 5: catch crop | Mil SEK |---|
| ES6 | Eco scheme 6 (spring tilling) | Mil SEK |---|
| NATSUB | National support for less favoured areas | Mil SEK |Natural or other area-specific constraints (ANC)|
| BIODIVSUB | Subsidy for biological diversity at permanent pasture | Mil SEK |---|
| BIODIVSUB2 | High subsidy for biological diversity at permanent pasture | Mil SEK |---|
| BIODIVSUB3 | Subsidy for biological diversity at top value pasture | Mil SEK |---|
| BIODIVSUBA | Subsidy for biological diversity at permanent pasture on Alvaret | Mil SEK |---|
| BIODIVSUBF | Subsidy for biological diversity at permanent pasture in forest | Mil SEK |---|
| BIODIVSUBM | Subsidy for biological diversity at permanent pasture on mosaik land | Mil SEK |---|
| BIODIVSUBG | Subsidy for biological diversity at permanent pasture on low productive land (grasfattig) | Mil SEK |---|
| BIODIVSUBC | Subsidy for biological diversity at permanent chalet pasture | Mil SEK |---|
| BIODIVSUBS | Subsidy for biological diversity at land with hay meadow | Mil SEK |---|
| ENERBGR | Breadgrains used for energy | 1000 ton |---|
| ENERCGR | Coarse grains used for energy | 1000 ton |---|
| ENEROILG | Oil grains used for energy | 1000 ton |---|
| MISCRCPT | Miscellaneous receipt |---|---|
| DPTRANR | Dairy processing transfer receipt | Mil SEK |---|
| CBONDING | Changed bonding of carbon in the soil | 1000 ton |---|


INFO from original GAMS data table:					
* Added 1.000 on the chalet pasture (fabodsbete) for the houses. Assumed 20 ha per house					

***

## 8. BPRN(PR,SDP)	National data for regional product demand parameters
| 1 | 2 |
|---|---|
| Data description |  |
| Sets |  |
| Ancestor of | |
| Source ||
| Info | -  <br>-  <br>-  |
Ancestor of:
* BPR(R,PR,SDP)  Regional product demand parameters

Values determine the elements of dynamic sets PRED and PRFD.

INFO from original GAMS data table:
* Notes: Elasticities are taken from USMP. Values rounded to the nearest tenth.  Dry milk					
* elasticity is assumed. Elasticities are assumed equal across regions and are assumed					
* to hold at the prices and quantities shown.					
* Livestock subsidies are in Euro and later changed to SEK.					
* Prices for sugar, egg and eco are updated to 2019					
* Volum of wild berries is estimated and excluded from fruit					
* Consumption updated to 2023/2022. Data from SJV					

***

## 9. BPSI_SA(SA,PS)	Subregional prices of infinite elastic products
| 1 | 2 |
|---|---|
| Data description |  |
| Sets |  |
| Ancestor of | |
| Source ||
| Info | -  <br>-  <br>-  |
Ancestor of:
* BPSI(SR,PS) Subregional prices of infinite elastic products
* BPS(R,SR,PS,SDP) Subregional product demand parameters
Values determine the elements of dynamic sets PSED and PSFD.


INFO from original GAMS data table:
* COMPSUB is "kompensationsbidraget" (LFA


***

## 10. BXR(R,PR,TRD)	Export parameters for regional products
| 1 | 2 |
|---|---|
| Data description |  |
| Sets |  |
| Ancestor of | |
| Source ||
| Info | -  <br>-  <br>-  |
INFO from original GAMS data table:	
* Export price for grain and oilgrain is Swedish average producer price 2017-2021, SJV.
* Export price for rapeseed oil is EU market price 2017-2021 from OECD minus transport 1000 km.
* Export price for cheese, butter and drymilk is EU market price 2017-2021 from OECD.
* Export price egg, beef, sheep, poutry and pork is import price minus transport 1000 km.
* Slaughter marginal is added below for beef and pork.

***

## 11. CONST(IP,AS)	Constraints on crop rotation etc.
| 1 | 2 |
|---|---|
| Data description |  |
| Sets |  |
| Ancestor of | |
| Source ||
| Info | -  <br>-  <br>-  |
INFO from original GAMS data table:		

***

## 12. DT(RS,RD)	Distance from source region to destination region
| 1 | 2 |
|---|---|
| Data description |  |
| Sets |  |
| Ancestor of | |
| Source ||
| Info | -  <br>-  <br>-  |
INFO from original GAMS data table:
* Notes: Distances measured from the following cities: R1: Umea, R2:Bollnas, R3:Stockholm, R4:Goteborg, R5:Vaxjo, R6:Lund.

***

## 13. ECR(R,CR,IP)	Unit input and product coef for regional processing activities
| 1 | 2 |
|---|---|
| Data description |  |
| Sets |  |
| Ancestor of | |
| Source ||
| Info | -  <br>-  <br>-  |
Positive value implies net use and negative implies net production.

INFO from original GAMS data table:
* Notes: Data for oil grain are from JEM 1990:12; P-COST is the difference between sales value and the cost of oil grain; P-COST for dairy products are ATC from Hans Andersson.

***

## 14. ECR2(R,CR,IP)	Unit input and product coef for regional retail activities
| 1 | 2 |
|---|---|
| Data description |  |
| Sets |  |
| Ancestor of | |
| Source ||
| Info | -  <br>-  <br>-  |

INFO from original GAMS data table:

***

## 15. ECR3(R,CR,IP)	Unit input and product coef for regional production activities
| 1 | 2 |
|---|---|
| Data description |  |
| Sets |  |
| Ancestor of | |
| Source ||
| Info | -  <br>-  <br>-  |
INFO from original GAMS data table:

***

## 16. MANURE(AS,IP)	NPK for livestock activities
| 1 | 2 |
|---|---|
| Data description |  |
| Sets |  |
| Ancestor of | |
| Source ||
| Info | -  <br>-  <br>-  |
INFO from original GAMS data table:	Emissions or what?

***

## 17. NSUB(AS,SR)	Potential for national subsidies
| 1 | 2 |
|---|---|
| Data description |  |
| Sets |  |
| Ancestor of | |
| Source ||
| Info | -  <br>-  <br>-  |
INFO from original GAMS data table:

***

## 18. NUTRIENT(P,NUTX)	Content of nutrients in products (KJ per 100g or g per 100g)
| 1 | 2 |
|---|---|
| Data description |  |
| Sets |  |
| Ancestor of | |
| Source ||
| Info | -  <br>-  <br>-  |
INFO from original GAMS data table:
* Not: Data from SJV and Swedish food Agency (Livsmedelsverket

***

## 19. POP(R)	Population separated in regions
| 1 | 2 |
|---|---|
| Data description |  |
| Sets |  |
| Ancestor of | |
| Source ||
| Info | -  <br>-  <br>-  |
INFO from original GAMS data table:

***

## 20. PRODCOEFC_SA(AS,IP,SA)	Unit input and product coef for crop prod act by support areas
| 1 | 2 |
|---|---|
| Data description |  |
| Sets |  |
| Ancestor of | |
| Source ||
| Info | -  <br>-  <br>-  |
INFO from original GAMS data table:
* Data from SJV.
* The bread grain part of rape is for crop rotation.
* Data for rye are adjusted in region 5a, 5b and 6s.
* N and P leakage data from SOIL-NDB.

***

## 21. PRODCOEFC2_PO(AS,IP,PO)	Unit input and product coef for pesticide use by PO8
| 1 | 2 |
|---|---|
| Data description |  |
| Sets |  |
| Ancestor of | |
| Source ||
| Info | -  <br>-  <br>-  |
INFO from original GAMS data table:

***

## 22. PRODCOEFL_SA(AS,IP,SA)	Unit input and product coef for livestock prod act by support areas
| 1 | 2 |
|---|---|
| Data description |  |
| Sets |  |
| Ancestor of | |
| Source ||
| Info | -  <br>-  <br>-  |
INFO from original GAMS data table:
* Data from dbull2 buildings and environmental effects are included in dcows.
* DAIRYFAC cost 73000 SEK/cow, inv sub 15 % interest rate 3 % on 60 %, depreciation of equipment 10 % and building 4 %, equipment takes 40 % of construction cost. 20 % higher in north.
* BEEFCFAC cost 10000 SEK/cow, interest rate 4 % on half, depreciation of equipment 10 % and building 2 %, equipment takes 40 % of construction cost.
* SOWFAC3 cost 35000 SEK/sow (50 sows
* depreciation of equipment 10 % and building 5 %, equipment takes 50 % of construction cost.
* PLTRYFAC3 cost 220000 SEK/1000, interest rate 4 % on half, depreciation of equipment 10 % and building 5 %, equipment takes 50 % of construction cost.
* Costs in northern Sweden are up to 25 % higher than in southern Sweden.
* PLTRY data from SLU-Info, other data from LES.

***

## 23. UT(IP)	Unit transportation cost per 1000 kilometers
| 1 | 2 |
|---|---|
| Data description |  |
| Sets |  |
| Ancestor of | |
| Source ||
| Info | -  <br>-  <br>-  |
INFO from original GAMS data table:
* Notes: Data are based on information from VASTAB, a transport company. Livestock are based on fees from slaughter companies.

***
