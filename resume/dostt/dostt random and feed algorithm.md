user 
expert

expert ( )

random ( expert_id : )


booking ( max duration balance/audio_charge)
	
- bookingrequest
- audio
- video


- cohort ( New, repeat,   new repeat and mix)
- call history
	- expert 
- score 
	- weekly score ( 5)
		- features 
			- pick up rate 
				- l -- r 80%
			- call connection TAT  ( quickly they connect the call )
			- avg call duration


	- live ( today's X hour data) 15 min
		- live pick up rate 
		- live tat
		- talk time thresold

weekly score 
expert_id
algorithm
score
date


redis
weekly_socre:algorithm:expert_id:-> score

score: 


live: cohort --> {expert_id:score...}

language:audio -> expert_id ( )
vidio -> expert_id

hindi_gujrat:audio --> 


- call history
- cohort
- score
	- live ()
	- weekly
```mermaid
flowchart LR
  %% Database tables
  subgraph DB["Database Tables"]
    Bkg[Booking]
    Exp[Expert]
    Cust[Customer]
    Feat[Feature]
    Fact[Factor]
    FeatCrit[Feature_Criteria]
    FactoryCrit[Factory_Criteria]
  end

  %% Scheduled tasks
  subgraph Scheduled_Tasks
    CohortTask[Cohort_Calc 5AM_daily]
    RatingTask[SDT_Rating 5AM_daily]
    LiveRatingTask[SDT_Live_Rating every_15_min]
  end

  %% Call history task
  CallHistoryTask[Call_History_Task triggered_on_user_feed_open]

  %% SDT Cohorts
  subgraph Cohorts
    UserNew[User_Cohort_New]
    UserRepeat[User_Cohort_Repeat]
    SDTNew[SDT_Cohort_New]
    SDTRepeat[SDT_Cohort_Repeat]
    SDTMix[SDT_Cohort_Mix]
  end

  %% Cohort scoring mapping
  UserNew -->|New_to_New_100_percent| SDTNew
  UserNew -->|New_to_Repeat_90_percent| SDTRepeat
  UserNew -->|New_to_Mix_0_percent| SDTMix

  UserRepeat -->|Repeat_to_Repeat_100_percent| SDTRepeat
  UserRepeat -->|Repeat_to_New_90_percent| SDTNew
  UserRepeat -->|Repeat_to_Mix_0_percent| SDTMix

  %% SDT Rating factors
  subgraph SDT_Rating_Def
    F1[Pickup_Rate_7d_weight_40]
    F2[Avg_Call_Duration_7d_weight_30]
    F3[Calls_Connected_7d_weight_20]
    F4[Call_Connection_TAT_7d_weight_10]
    FinalRating[Final_Rating_formula_F1r1_plus_F2r2_plus_F3r3_plus_F4r4_div_100]
  end

  F1 --> FinalRating
  F2 --> FinalRating
  F3 --> FinalRating
  F4 --> FinalRating

  %% Rating to score tiers
  subgraph Rating_Tiers
    TierA[Rating_gt_4_5_score_10M]
    TierB[Rating_4_to_4_5_score_8M]
    TierC[Rating_3_to_4_score_6M]
    TierD[Rating_2_to_3_score_4M]
    TierE[Rating_1_to_2_score_0]
  end

  FinalRating --> TierA
  FinalRating --> TierB
  FinalRating --> TierC
  FinalRating --> TierD
  FinalRating --> TierE

  %% Live metrics and cache keys
  subgraph Live_Calc
    PickupLiveTask[Compute_Pickup_Rate_Last_12h]
    TATLiveTask[Compute_TAT_Last_12h]
    TalkThreshold[Talktime_Threshold_Daily]
    CacheKey1[Cache_SDT_PICKUP_RATE_LIVE]
    CacheKey2[Cache_SDT_TAT_LIVE]
    CacheKey3[Cache_SDT_CALL_THRESHOLD]
    CacheCohortMap[Cache_Cohort_Map_per_locale_New_Repeat_Mix]
  end

  LiveRatingTask --> PickupLiveTask
  LiveRatingTask --> TATLiveTask
  LiveRatingTask --> TalkThreshold

  PickupLiveTask --> CacheKey1
  TATLiveTask --> CacheKey2
  TalkThreshold --> CacheKey3
  CohortTask --> CacheCohortMap
  RatingTask --> DBResult[Persist_SDT_Rating_in_DB]

  %% Random call flow
  subgraph Random_Call_Flow
    CheckUserCohort[Check_user_cohort_New_or_Repeat]
    FetchCohortList[Fetch_cohort_list_from_cache]
    AddCallHistoryScore[Add_call_history_score]
    SortByScore[Sort_experts_descending]
    ReturnTop[Return_top_expert]
  end

  CheckUserCohort --> FetchCohortList
  FetchCohortList --> AddCallHistoryScore
  AddCallHistoryScore --> SortByScore
  SortByScore --> ReturnTop

  %% Call history integration
  CallHistoryTask --> DB
  CallHistoryTask --> CallHistoryCache[Call_History_data]
  AddCallHistoryScore --> CallHistoryCache

  %% Database links
  DB --> CohortTask
  DB --> RatingTask
  DB --> CallHistoryTask

  %% Variants
  VariantA[Variant_A_prioritize_new_SDT_no_recent_user_calls]
  VariantB[Variant_B_prioritize_repeat_SDT_with_high_duration]
  CallHistoryCache --> VariantA
  CallHistoryCache --> VariantB

  ReturnTop --> Exp

  style DB fill:#ffffff,stroke:#333,stroke-width:1px

```

