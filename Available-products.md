The available CaSPAr products are:

1. Global Ensemble Prediction System (GEPS; archived since 06/2017)
2. Global Deterministic Prediction System (GDPS; archived since 06/2017)
3. Regional Ensemble Prediction System (REPS; archived since 06/2017)
4. Regional Deterministic Prediction System (RDPS; archived since 06/2017)

GEPS                                 | GDPS                                  | REPS                                 | RDPS
:----------------------------------: | :-----------------------------------: | :----------------------------------: | :-----------------------------------:
[[images/test_geps_domain_ECCC.png]] |  [[images/test_gdps_domain_ECCC.png]] | [[images/test_reps_domain_ECCC.png]] | [[images/test_rdps_domain_ECCC.png]]


5. Regional Deterministic Reforecast System (RDRS_v1; hourly dataset from 01/2010 to 12/2014)
6. Regional Deterministic Reforecast System (RDRS_v2; hourly dataset from 01/2000 to 12/2017; 01/1980 to 12/1999 pending)

RDRS_v1 (precipitation)                   | RDRS_v1 (other variables than precipitation not released yet) | RDRS_v2 (not released yet)
:---------------------------------------: | :---------------------------------------:      | :---------------------------------------:
[[images/test_rdrs_prec_domain_ECCC.png]] | [[images/test_rdrs_temp_domain_ECCC.png]]      | [[images/test_rdrsv2_domain_ECCC.png]]

7. High-Resolution Deterministic Prediction System (HRDPS; archived since 06/2017)
8. Canadian Land Data Assimilation System (CaLDAS; archived since 06/2017)

HRDPS                                 | CaLDAS
:-----------------------------------: | :-----------------------------------:
[[images/test_hrdps_domain_ECCC.png]] | [[images/test_caldas_domain_ECCC.png]]

9.  Canadian Precipitation Analysis- coarse resolution experimental (CaPA_coarse_exp; archived Jan 1, 2002 to Jun 30, 2012)
10. Canadian Precipitation Analysis- coarse resolution operational (CaPA_coarse; archived since 09/2012)
11. Canadian Precipitation Analysis- fine resolution experimental (CaPA_fine_exp; archived June 1, 2017 to March 2, 2018)
12. Canadian Precipitation Analysis- fine resolution operational (CaPA_fine; archived since March 3, 2018)

CaPA_coarse_exp                            | CaPA_coarse                                | CaPA_fine_exp                              | CaPA_fine
:----------------------------------------: | :----------------------------------------: | :----------------------------------------: | :-----------------------------------:
[[images/test_capacoarseexp_domain_ECCC.png]] |  [[images/test_capacoarse_domain_ECCC.png]]  | [[images/test_capafine_domain_ECCC.png]] |  [[images/test_capafine_domain_ECCC.png]]


The details of the archived products are given in the table below. Please be aware that these specifications are subject to changes. The presented details are valid between June 2017 and December 2017.

   | Product | Archived since | Archived until | Forecasted time steps [h]  | Issues | Ensemble size | Number of variables | Resolution | Memory [GB/month] |
   | :---------- | :--------- | :---- | :------------------------- | :----- | ------------: | ------------------: | ---------: | ----------------: |
   | GEPS        | 2017-05-23 | today | 1,2,..., 72, 96,..., 384   | 2/day  | 21            | 55                  | ~50.0km    | 6700              |
   | GDPS        | 2017-05-22 | today | 1,2,..., 144, 147,..., 240 | 2/day  | 1             | 55                  | ~25.0km    | 506               | 
   | REPS        | 2017-05-23 | today | 1,2,..., 72                | 2/day  | 21            | 52                  | ~15.0km    | 1902              |
   | RDPS        | 2015-01-01 | today | 1,2,..., 84                | 4/day  | 1             | 55                  | ~10.0km    | 723               |
   | RDRS_v1     | 2010-01-01 | 2014-12-31 | 1,2,..., 24           | 1/day  | 1             | 12                  | ~15.0km    | 5                 | 
   | RDRS_v2     | 2000-01-01 | 2017-12-31 | 1,2,..., 24           | 1/day  | 1             | 15                  | ~10.0km    | 11                | 
   | HRDPS       | 2017-05-22 | today | 1,2,..., 48                | 4/day  | 1             | 50                  | ~2.5km     | 910               |
   | CaLDAS      | 2017-05-22 | today | N/A                        | 8/day  | 25            | 14                  | ~2.5km     | 281               | 
   | CaPA_coarse_exp | 2002-01-01 | 2012-06-30 | N/A               | 4/day  | 1             | 2                   | ~10.0km    | 1                 | 
   | CaPA_coarse     | 2012-09-17 | today      | N/A               | 4/day  | 1             | 2                   | ~10.0km    | 1                 |
   | CaPA_fine_exp   | 2016-06-01 | 2018-03-02 | N/A               | 4/day  | 1             | 2                   | ~2.5km     | 2                 | 
   | CaPA_fine       | 2018-03-03 | today      | N/A               | 4/day  | 1             | 2                   | ~2.5km     | 2                 | 
   