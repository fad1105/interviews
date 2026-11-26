	
	
	example 
	property 
	- reachage
	- LTV
	- AOV
	- 
	
	
	
so now campaign need 4 things 
- cohort
- package group 
- offer group
- varients
	```mermaid
	stateDiagram-v2
	cohortManagement : Cohort Management
	note left of cohortManagement
		manages cohort and cohort config
		method : 
			evalute cohorts
	end note
	
	VarientManagment: Varient Managment
	note left of VarientManagment
		manages  varient
		method:
			get user varient using Growthbook or hash function
	end note
	
	CampaignManagement : Campaign Management
	note right of CampaignManagement
		manages Campaign
	end note
	
	OfferMangement : Offer Mangement
	note right of OfferMangement
		manages offer
		method: 
			get offer
	end note
	
	PackageManagement : Package Management
	note right of PackageManagement
		manages package
		method: 
			get packages 
	end note
	
	CampaginConfiguration : campagin configs
	note left of CampaginConfiguration
		manages campaign configs
	end note
	
	
		VarientManagment --> CampaginConfiguration
		VarientManagment --> PackageManagement
		VarientManagment --> OfferMangement
		CampaginConfiguration --> cohortManagement
		CampaginConfiguration --> CampaignManagement
	```
	
	
	API: `v1/packages/`
	
	- find cohort
	- find varient 
	- build campaign
	
	
	
	
	
	```mermaid
	stateDiagram-v2
	    direction TB
	
	    [*] --> Initial_Request
	    Initial_Request: User requests /offer
	
	    Initial_Request --> Campaign_Location_Filtering
	    Campaign_Location_Filtering: Server filters active campaigns by user's location
	
	    Campaign_Location_Filtering --> Cohort_Evaluation
	    Cohort_Evaluation: User properties matched against targeted cohorts of filtered campaigns
	
	    Cohort_Evaluation --> No_Eligible_Campaign : [No campaign matches cohorts]
	    Cohort_Evaluation --> Campaign_Selected : [One or more campaigns match]
	
	    Campaign_Selected --> Variant_Assignment 
	
	    Variant_Assignment --> Content_Resolution_From_Variant
	    Content_Resolution_From_Variant: Package group, offer group, banner resolved from assigned variant 
	
	
	
	    Content_Resolution_From_Variant --> Offer_Presented
	    Offer_Presented: Final campaign view (packages, offers, banner) is built and returned to user
	
	    No_Eligible_Campaign --> Fallback_Or_No_Offer
	    Fallback_Or_No_Offer: User sees a default experience or no special offer
	
	    Offer_Presented --> [*]
	    Fallback_Or_No_Offer --> [*]
	```
	
	
	
	# final combined generlize approch 
	
	
	```mermaid
	graph
		CampaignConfig -->campaign
		CampaignConfig --> varient
		varient --> packages
		varient --> offers
		varient --> creatives
		CampaignConfig --> cohort
	```


user property
- salary
- 

last order


object paramer


fetch


	
campaign 
campaignConfig 
- cohort_id
- rollout
- priority
	- 0

cohort
- condition 
	- json

varient
- json
	- pakaged_id
	- offer_id
	- creatives_id
- rollout



### Matrimony : get packages api flow
	
	```mermaid
	stateDiagram-v2
	
	find_eligible_campaigns: find eligible campaigns by cohorts
	find_varients : get the  varients entities foreach campaigns
	maximize_offer: maximize the benifit for the user 
	
	get_campaigns : get the campaign by parameter(location)
	get_cohorts : get cohort from campaigns
	evalute_cohorts: evalute cohorts by user property
	get_camaigns_cohorts : get the campaigns by cohorts
	get_varient_from_growthbook : get the varient from growthbook(builtin)
	get_entities : get the all entities atteched to the varient
	
	
		[*]-->find_eligible_campaigns
		find_eligible_campaigns --> find_varients
		find_varients --> maximize_offer
		maximize_offer --> build
		build --> [*]
	
		state find_eligible_campaigns{
			direction LR 
			get_campaigns --> get_cohorts
			get_cohorts --> evalute_cohorts
			evalute_cohorts --> get_camaigns_cohorts 
		}
	
		state find_varients{ 
			direction LR
			get_varient_from_growthbook --> get_entities
		}
	```
	

