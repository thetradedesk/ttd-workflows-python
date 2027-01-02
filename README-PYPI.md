# ttd-workflows-python

<!-- Start Summary [summary] -->
## Summary

Workflows Service: 
This service provides operations for commonly used workflows on The Trade Desk's platform.
In addition, this service provides generic operations for submitting:

- GraphQL API requests
- REST API requests

For further explanation on the entities encountered in this documentation (e.g.,
[campaigns](https://partner.thetradedesk.com/v3/portal/api/doc/Campaigns) and
[ad groups](https://partner.thetradedesk.com/v3/portal/api/doc/AdGroup)), visit the
[Partner Portal](https://partner.thetradedesk.com/v3/portal/api/doc/ApiUseCases).
<!-- End Summary [summary] -->

<!-- Start Table of Contents [toc] -->
## Table of Contents
<!-- $toc-max-depth=2 -->
* [ttd-workflows-python](https://github.com/thetradedesk/ttd-workflows-python/blob/master/#ttd-workflows-python)
  * [SDK Installation](https://github.com/thetradedesk/ttd-workflows-python/blob/master/#sdk-installation)
  * [IDE Support](https://github.com/thetradedesk/ttd-workflows-python/blob/master/#ide-support)
  * [SDK Example Usage](https://github.com/thetradedesk/ttd-workflows-python/blob/master/#sdk-example-usage)
  * [Authentication](https://github.com/thetradedesk/ttd-workflows-python/blob/master/#authentication)
  * [Available Resources and Operations](https://github.com/thetradedesk/ttd-workflows-python/blob/master/#available-resources-and-operations)
  * [Retries](https://github.com/thetradedesk/ttd-workflows-python/blob/master/#retries)
  * [Error Handling](https://github.com/thetradedesk/ttd-workflows-python/blob/master/#error-handling)
  * [Server Selection](https://github.com/thetradedesk/ttd-workflows-python/blob/master/#server-selection)
  * [Custom HTTP Client](https://github.com/thetradedesk/ttd-workflows-python/blob/master/#custom-http-client)
  * [Resource Management](https://github.com/thetradedesk/ttd-workflows-python/blob/master/#resource-management)
  * [Debugging](https://github.com/thetradedesk/ttd-workflows-python/blob/master/#debugging)

<!-- End Table of Contents [toc] -->

<!-- Start SDK Installation [installation] -->
## SDK Installation

> [!NOTE]
> **Python version upgrade policy**
>
> Once a Python version reaches its [official end of life date](https://devguide.python.org/versions/), a 3-month grace period is provided for users to upgrade. Following this grace period, the minimum python version supported in the SDK will be updated.

The SDK can be installed with *uv*, *pip*, or *poetry* package managers.

### uv

*uv* is a fast Python package installer and resolver, designed as a drop-in replacement for pip and pip-tools. It's recommended for its speed and modern Python tooling capabilities.

```bash
uv add ttd-workflows
```

### PIP

*PIP* is the default package installer for Python, enabling easy installation and management of packages from PyPI via the command line.

```bash
pip install ttd-workflows
```

### Poetry

*Poetry* is a modern tool that simplifies dependency management and package publishing by using a single `pyproject.toml` file to handle project metadata and dependencies.

```bash
poetry add ttd-workflows
```

### Shell and script usage with `uv`

You can use this SDK in a Python shell with [uv](https://docs.astral.sh/uv/) and the `uvx` command that comes with it like so:

```shell
uvx --from ttd-workflows python
```

It's also possible to write a standalone Python script without needing to set up a whole project like so:

```python
#!/usr/bin/env -S uv run --script
# /// script
# requires-python = ">=3.10"
# dependencies = [
#     "ttd-workflows",
# ]
# ///

from ttd_workflows import Workflows

sdk = Workflows(
  # SDK arguments
)

# Rest of script here...
```

Once that is saved to a file, you can run it with `uv run script.py` where
`script.py` can be replaced with the actual file name.
<!-- End SDK Installation [installation] -->

<!-- Start IDE Support [idesupport] -->
## IDE Support

### PyCharm

Generally, the SDK will work well with most IDEs out of the box. However, when using PyCharm, you can enjoy much better integration with Pydantic by installing an additional plugin.

- [PyCharm Pydantic Plugin](https://docs.pydantic.dev/latest/integrations/pycharm/)
<!-- End IDE Support [idesupport] -->

## SDK Example Usage

### Example: Submit job to retrieve third-party data

```python
import os
from ttd_workflows import Workflows


with Workflows(
    server="sandbox",
    ttd_auth=os.getenv("WORKFLOWS_TTD_AUTH", ""),
) as workflows:

    res = workflows.dmp.get_third_party_data_job(request={
        "partner_id": "<id>",
        "query_shape": "nodes {id name}"
    })

    assert res.standard_job_submit_response is not None
    print(res.standard_job_submit_response)
```

([Reference](https://ttd-workflows.apidocumentation.com/reference#tag/dmp/post/standardjob/thirdpartydata))

### Example: Check status for third-party data retrieval job using job ID returned from submit job

```python
import os
from ttd_workflows import Workflows


with Workflows(
    server="sandbox",
    ttd_auth=os.getenv("WORKFLOWS_TTD_AUTH", ""),
) as workflows:

    res = workflows.job_status.get_job_status(id=<id>)

    assert res.standard_job_status_response is not None
    print(res.standard_job_status_response)
```

([Reference](https://ttd-workflows.apidocumentation.com/reference#tag/job-status/get/standardjob/{id}/status))

### Example: Create campaign with minimal configuration

```python
import pprint
import os
import ttd_workflows
from ttd_workflows import Workflows
from ttd_workflows.utils import parse_datetime


with Workflows(
    server="sandbox",
    ttd_auth=os.getenv("WORKFLOWS_TTD_AUTH", ""),
) as workflows:

    res = workflows.campaign.create(request={
        "primary_input": {
            "name": "<value>",
            "advertiser_id": "<id>",
            "seed_id": "<id>", # required, unless the advertiser has a default seed defined
            "start_date_in_utc": parse_datetime("2026-07-08T10:52:56.944Z"),
            "primary_channel": ttd_workflows.CampaignChannelType.DOOH,
            "primary_goal": {
                 "maximize_reach": True
            }
        }})

    assert res.campaign_payload is not None
    pprint.pprint(vars(res.campaign_payload.campaign))
```

([Reference](https://ttd-workflows.apidocumentation.com/reference#tag/campaign/post/campaign))

### Example: Submit GraphQL request

```python
import pprint
import os
from ttd_workflows import Workflows


with Workflows(
    server="sandbox",
    ttd_auth=os.getenv("WORKFLOWS_TTD_AUTH", ""),
) as workflows:

    query = """
query Advertiser($id: ID!) {
    advertiser(id: $id) {
        name
        totalCampaignChannelCount
        totalFunnelLocationCount
        useImpressionsOnlyBudgeting
        vettingStatus
        suggestedMeasurementProviderCategories
    }
}
"""

    res = workflows.graph_ql_request.submit_graph_ql_request(request={
        "request": query,
        "variables": {
            "id": "<id>"
        }
    })

    assert res.object is not None
    print(pprint.pprint(res.object))
```

([Reference](https://ttd-workflows.apidocumentation.com/reference#tag/graphql-request/post/graphqlrequest))

### Example: Submit bulk GraphQL query job

Note: If you submit a GraphQL bulk query job (instead of a standard GraphQL request as shown above), any paginated and nested data is fully iterated and returned in a single output file.

```python
import os
import time
from ttd_workflows import Workflows


with Workflows(
    server="sandbox",
    ttd_auth=os.getenv("WORKFLOWS_TTD_AUTH", ""),
) as workflows:

    query = """
query AudiencesAcrossAdvertisers {
  partner(id: "<id>") {
    id
    name
    advertisers {
      nodes {
        id
        name
        adGroups {
          nodes {
            id
            name
            audience {
              id
              name
              activeUniques {
                householdCount
                idsConnectedTvCount
                idsCount
                idsInAppCount
                idsWebCount
                lastUpdated
                personsCount
              }
            }
          }
        }
      }
    }
  }
}
"""

    res = workflows.graph_ql_request.submit_graph_ql_query_job(request={
        "query": query,
    })

    assert res.graph_ql_query_job_response is not None
    print(res.graph_ql_query_job_response.payload.data.id)
```

([Reference](https://ttd-workflows.apidocumentation.com/reference#tag/graphql-request/post/graphqlqueryjob))

### Example: Check status for bulk GraphQL query job

```python
import os
from ttd_workflows import Workflows


with Workflows(
    server="sandbox",
    ttd_auth=os.getenv("WORKFLOWS_TTD_AUTH", ""),
) as workflows:
    res = workflows.job_status.get_graph_ql_query_job_status(id="<id>")

    assert res.graph_ql_query_job_retrieval_response is not None

    print(f"Job completion: {res.graph_ql_query_job_retrieval_response.job.completion_percentage}%\n")
    if int(res.graph_ql_query_job_retrieval_response.job.completion_percentage) == 100:
        print(f"Result URL: {res.graph_ql_query_job_retrieval_response.job.url}\n")
        print(f"Raw result: {res.graph_ql_query_job_retrieval_response.job.raw_result}\n")

```

([Reference](https://ttd-workflows.apidocumentation.com/reference#tag/job-status/get/graphqlqueryjob/{id}))

### Example: Submit REST request (GET)

```python
import os
import ttd_workflows
from ttd_workflows import Workflows


with Workflows(
    server="sandbox",
    ttd_auth=os.getenv("WORKFLOWS_TTD_AUTH", ""),
) as workflows:

    res = workflows.rest_request.submit_rest_request(request={
        "method_type": ttd_workflows.RestAPIMethodType.GET,
        "endpoint": "campaign/<id>",
    })

    assert res.object is not None
    print(res.object)
```

([Reference](https://ttd-workflows.apidocumentation.com/reference#tag/rest-request/post/restrequest))

### Example: Submit REST request (PUT/POST)

NOTE: PUT/POST syntax is equivalent to GET, with the additional `dataBody` field.

```python
import json
import os
from datetime import datetime, timezone

import ttd_workflows
from ttd_workflows import Workflows


with Workflows(
    server="sandbox",
    ttd_auth=os.getenv("WORKFLOWS_TTD_AUTH", ""),
) as workflows:

    now = datetime.now().isoformat(timespec="milliseconds")

    res = workflows.rest_request.submit_rest_request(request={
        "method_type": ttd_workflows.RestAPIMethodType.PUT,
        "endpoint": "adgroup",
        "dataBody": json.dumps({
            "adGroupId": "<id>",
            "description": f"updated by Python SDK: {now}"
        })
    })

    assert res.object is not None
    print(res.object)
```

([Reference](https://ttd-workflows.apidocumentation.com/reference#tag/rest-request/post/restrequest))

<!-- No SDK Example Usage [usage] -->

<!-- Start Authentication [security] -->
## Authentication

### Per-Client Security Schemes

This SDK supports the following security scheme globally:

| Name       | Type   | Scheme  | Environment Variable |
| ---------- | ------ | ------- | -------------------- |
| `ttd_auth` | apiKey | API key | `WORKFLOWS_TTD_AUTH` |

To authenticate with the API the `ttd_auth` parameter must be set when initializing the SDK client instance. For example:
```python
import os
import ttd_workflows
from ttd_workflows import Workflows


with Workflows(
    ttd_auth=os.getenv("WORKFLOWS_TTD_AUTH"),
) as workflows:

    res = workflows.ad_groups.create(request={
        "primary_input": {
            "is_enabled": False,
            "description": "twine from gosh poor safely editor astride vice lost and",
            "budget": {
                "allocation_type": ttd_workflows.AllocationType.MAXIMUM,
                "budget_in_advertiser_currency": 3786.02,
                "budget_in_impressions": 783190,
                "daily_target_in_advertiser_currency": 9747.02,
                "daily_target_in_impressions": 985999,
            },
            "base_bid_cpm_in_advertiser_currency": 3785.04,
            "max_bid_cpm_in_advertiser_currency": 7447.3,
            "audience_targeting": {
                "audience_id": {
                    "value": "<value>",
                },
                "audience_accelerator_exclusions_enabled": True,
                "audience_booster_enabled": True,
                "audience_excluder_enabled": True,
                "audience_predictor_enabled": False,
                "cross_device_vendor_list_for_audience": [
                    107263,
                ],
                "recency_exclusion_window_in_minutes": 90062,
                "target_trackable_users_enabled": True,
                "use_mc_id_as_primary": True,
            },
            "roi_goal": {
                "maximize_reach": True,
                "maximize_ltv_incremental_reach": False,
                "cpc_in_advertiser_currency": 2280.31,
                "ctr_in_percent": None,
                "nielsen_otp_in_percent": 5175.21,
                "cpa_in_advertiser_currency": 2544.37,
                "return_on_ad_spend_percent": 8201.47,
                "vcr_in_percent": 4846.08,
                "viewability_in_percent": None,
                "vcpm_in_advertiser_currency": 4649.53,
                "cpcv_in_advertiser_currency": 313.95,
                "miaozhen_otp_in_percent": 4704.1,
                "new_buyer_target_value": 287261,
            },
            "associated_bid_lists": [
                {
                    "bid_list_id": "<id>",
                    "is_enabled": False,
                    "is_default_for_dimension": True,
                },
            ],
            "creative_ids": None,
            "custom_labels": [
                "<value 1>",
                "<value 2>",
            ],
            "owned_bid_lists": [
                {
                    "name": "<value>",
                    "adjustment_type": ttd_workflows.BidListAdjustmentType.INCLUSION,
                    "resolution_type": ttd_workflows.MultipleMatchResolutionType.APPLY_MINIMUM_ADJUSTMENT,
                    "dimensions": None,
                    "bid_lines": [
                        ttd_workflows.BidLineCreateInput(
                            ad_format_id="<id>",
                            domain_fragment="<value>",
                            universal_category_taxonomy_id="<id>",
                            browser=ttd_workflows.Browser.FIREFOX,
                            browser_id=ttd_workflows.BrowserInput.WEB_VIEW,
                            carrier_id="<id>",
                            device_model_id=619516,
                            device_type=ttd_workflows.DeviceType.HOME_ASSISTANT,
                            geo_segment_id="<id>",
                            hour_of_week=196853,
                            language_id=None,
                            os_name="<value>",
                            private_contract_id="<id>",
                            recency_window_in_minutes=ttd_workflows.Int32Range(
                                min=310003,
                                max=830650,
                            ),
                            rendering_context=ttd_workflows.RenderingContext.MOBILE_OPTIMIZED_WEB,
                            supply_vendor_id="<id>",
                            temperature_bucket_in_celsius=ttd_workflows.DecimalRange(
                                min=5300.13,
                                max=6724.65,
                            ),
                            ads_txt_seller_type=ttd_workflows.AdsTxtSellerType.UNAUTHORIZED,
                            video_muted_state=ttd_workflows.VideoMutedState.SOMETIMES_AUTO_MUTED,
                            video_playback_type=ttd_workflows.VideoPlaybackType.INTERSTITIAL_SLIDER_FLOATING,
                            video_player_size=ttd_workflows.VideoPlayerSize.UNKNOWN,
                            video_quality=ttd_workflows.VideoQuality.PROSUMER,
                            video_skippability=ttd_workflows.VideoSkippability.UNKNOWN,
                            factual_proximity_target=ttd_workflows.FactualProximityTargetInput(
                                targeting_code_id=805010,
                                design_id=285917,
                            ),
                            impression_placement_value=None,
                            video_truth_score_range=ttd_workflows.DecimalRange(
                                min=None,
                                max=6170.87,
                            ),
                            video_viewability_score_range=ttd_workflows.DecimalRange(
                                min=8523.19,
                                max=694.2,
                            ),
                            display_viewability_score_range=ttd_workflows.DecimalRange(
                                min=3048.15,
                                max=8769.98,
                            ),
                            peer39_language_id="<id>",
                            double_verify_bot_avoidance_category=ttd_workflows.DoubleVerifyBotAvoidance.FRAUD_NO_ADS,
                            contextual_app_category_id="<id>",
                            publisher_id="<id>",
                            integral_viewability_category_id="<id>",
                            integral_viewability_category=ttd_workflows.IntegralViewabilityInput.IN_VIEW70,
                            integral_video_viewability_category_id="<id>",
                            integral_video_viewability_category=ttd_workflows.IntegralVideoViewabilityInput.IN_VIEW60,
                            double_verify_viewability_category=ttd_workflows.DoubleVerifyDisplayViewability.TOP50,
                            double_verify_video_viewability_category=ttd_workflows.DoubleVerifyVideoViewability.VIEWABILITY60,
                            peer39_viewability_category_id="<id>",
                            peer39_viewability_category=ttd_workflows.Peer39ViewabilityInput.TOP80,
                            video_completion_rate_score_range=ttd_workflows.DecimalRange(
                                min=2081.25,
                                max=547.05,
                            ),
                            internet_connection_input=ttd_workflows.InternetConnectionTypeInput.CELLULAR_NETWORK4_G,
                            internet_connection_type_id=ttd_workflows.InternetConnectionTypeInput.UNKNOWN,
                            internet_connection=ttd_workflows.InternetConnectionType.CELLULAR_NETWORK_UNKNOWN,
                            rtb_asia_page_quality_category=ttd_workflows.RTBAsiaViewability.BLOCK_MODERATE_AND_HIGH_RISK,
                            rtb_asia_video_page_quality_category=ttd_workflows.RTBAsiaViewability.BLOCK_MODERATE_AND_HIGH_RISK,
                            supply_path_optimization_list_id=974702,
                            market_type=ttd_workflows.MarketTypeBidList.PMP_NOT_SPECIFIED,
                            weather_condition=ttd_workflows.WeatherCondition.WIND,
                            frequency_adjustment=ttd_workflows.FrequencyAdjustmentInput(
                                counter_id="<id>",
                                times_shown=ttd_workflows.Int32Range(
                                    min=800683,
                                    max=874268,
                                ),
                            ),
                            seller_domain="<value>",
                            digital_out_of_home_venue_type_id="<id>",
                            native_placement_type=ttd_workflows.NativePlacementType.IN_FEED,
                            native_context_type=ttd_workflows.NativeContextType.ARTICLE,
                            idiosyncratic_segment=ttd_workflows.IdiosyncraticSegment.LIGHT_TV_VIEWERS2,
                            tencent_page_quality_category=ttd_workflows.TencentPageQualityInput.BLOCK_HIGH_RISK,
                            domain_class_id=659746,
                            geofence_third_party_data_and_brand=ttd_workflows.GeofenceThirdPartyDataAndBrandInput(
                                data_id=434109,
                                brand_id=None,
                            ),
                            genre_id="<id>",
                            livestream=ttd_workflows.Livestream.NOT_LIVE,
                            production_quality=ttd_workflows.ProductionQuality.UNKNOWN,
                            production_quality_id=ttd_workflows.ProductionQualityInput.PROSUMER,
                            content_rating_id="<id>",
                            content_duration=ttd_workflows.ContentDuration.BETWEEN90_AND105_MINUTES,
                            quality_score_range=ttd_workflows.DecimalRange(
                                min=3537.75,
                                max=None,
                            ),
                            atmospheric_condition=ttd_workflows.AtmosphericCondition.LOW,
                            marketplace_id="<id>",
                            audience_reach_percentage_tier=ttd_workflows.AudienceReachPercentageTier.UNKNOWN,
                            content_transparency=ttd_workflows.ContentTransparency.NON_TRANSPARENT,
                            full_referrer_url=ttd_workflows.FullReferrerURL.UNKNOWN,
                            likely_refresh_rate=ttd_workflows.LikelyRefreshRate.UNDER15,
                            rewarded=ttd_workflows.Rewarded.IS_REWARDED,
                            feed_id=254437,
                            live_event_id="<id>",
                            live_event_type_id="<id>",
                            extended_zip_code_group_segment_third_party_data_id=484608,
                            content_language_id=None,
                            ad_to_content_ratio_range=ttd_workflows.DecimalRange(
                                min=4649.53,
                                max=313.95,
                            ),
                            ads_in_view_range=ttd_workflows.DecimalRange(
                                min=4704.1,
                                max=None,
                            ),
                            bid_adjustment=9049.5,
                            volume_control_priority=ttd_workflows.VolumeControlPriority.TWO,
                            max_bid=3435.49,
                        ),
                    ],
                    "source": ttd_workflows.BidListSource.USER,
                    "associate_behavior": ttd_workflows.BidListAssociateBehavior.ASSOCIATE_AND_ENABLE,
                    "dimension_config": {
                        "geo": {
                            "location_context_type": ttd_workflows.LocationContextTypeInput.REALTIME,
                        },
                    },
                    "is_default_for_dimension": False,
                },
            ],
            "name": "<value>",
            "channel": ttd_workflows.AdGroupChannel.DISPLAY,
            "funnel_location": ttd_workflows.AdGroupFunnelLocation.CONSIDERATION,
            "market_type": ttd_workflows.MarketTypeInput.PRIVATE_MARKET_ONLY,
            "programmatic_guaranteed_private_contract_id": "<id>",
            "include_defaults_from_campaign": False,
        },
        "campaign_id": "<id>",
        "advanced_input": {
            "koa_optimization_settings": {
                "are_future_koa_features_enabled": False,
                "predictive_clearing_enabled": False,
            },
            "comscore_settings": {
                "is_enabled": False,
                "population_id": None,
                "demographic_member_ids": [
                    959580,
                    236376,
                ],
                "mobile_demographic_member_ids": [
                    664689,
                    827980,
                    21321,
                ],
            },
            "contract_targeting": {
                "allow_open_market_bidding_when_targeting_contracts": True,
            },
            "dimensional_bidding_auto_optimization_settings": [
                [],
                [],
            ],
            "is_use_clicks_as_conversions_enabled": False,
            "is_use_secondary_conversions_enabled": False,
            "nielsen_tracking_attributes": {
                "enhanced_reporting_option": ttd_workflows.EnhancedNielsenReportingOptionsInput.SITE,
                "gender": ttd_workflows.TargetingGenderInput.MALE,
                "start_age": ttd_workflows.TargetingStartAgeInput.TWENTY_FIVE,
                "end_age": ttd_workflows.TargetingEndAgeInput.SEVENTEEN,
                "countries": [
                    "<value 1>",
                    "<value 2>",
                    "<value 3>",
                ],
            },
            "new_frequency_configs": [
                {
                    "counter_name": None,
                    "frequency_cap": 375286,
                    "frequency_goal": 534735,
                    "reset_interval_in_minutes": 788122,
                },
            ],
            "inventory_targeting": {
                "deal_group_ids_to_include": [
                    "<value 1>",
                    "<value 2>",
                    "<value 3>",
                ],
                "deal_group_ids_to_exclude": [
                    "<value 1>",
                    "<value 2>",
                    "<value 3>",
                ],
                "deal_ids_to_exclude": [
                    117039,
                    278677,
                    217940,
                ],
                "deal_ids_to_include": None,
                "include_default_on_deals": True,
            },
            "is_non_decisioned": True,
            "flights": [
                {
                    "allocation_type": ttd_workflows.AllocationType.MAXIMUM,
                    "budget_in_advertiser_currency": 4070.96,
                    "budget_in_impressions": 901477,
                    "daily_target_in_advertiser_currency": 5847.35,
                    "daily_target_in_impressions": 257517,
                    "campaign_flight_id": 874887,
                },
            ],
            "caller_source": "<value>",
        },
        "validate_input_only": True,
    })

    assert res.ad_group_payload is not None

    # Handle response
    print(res.ad_group_payload)

```
<!-- End Authentication [security] -->

<!-- Start Available Resources and Operations [operations] -->
## Available Resources and Operations

<details open>
<summary>Available methods</summary>

### [AdGroup](https://github.com/thetradedesk/ttd-workflows-python/blob/master/docs/sdks/adgroup/README.md)

* [create_ad_groups_job](https://github.com/thetradedesk/ttd-workflows-python/blob/master/docs/sdks/adgroup/README.md#create_ad_groups_job) - Submit a job to create multiple new ad groups
* [update_ad_groups_job](https://github.com/thetradedesk/ttd-workflows-python/blob/master/docs/sdks/adgroup/README.md#update_ad_groups_job) - Submit a job to update multiple ad groups

### [AdGroups](https://github.com/thetradedesk/ttd-workflows-python/blob/master/docs/sdks/adgroups/README.md)

* [create](https://github.com/thetradedesk/ttd-workflows-python/blob/master/docs/sdks/adgroups/README.md#create) - Create a new ad group
* [update](https://github.com/thetradedesk/ttd-workflows-python/blob/master/docs/sdks/adgroups/README.md#update) - Update an ad group
* [archive](https://github.com/thetradedesk/ttd-workflows-python/blob/master/docs/sdks/adgroups/README.md#archive) - Archive multiple ad groups

### [Campaign](https://github.com/thetradedesk/ttd-workflows-python/blob/master/docs/sdks/campaign/README.md)

* [create](https://github.com/thetradedesk/ttd-workflows-python/blob/master/docs/sdks/campaign/README.md#create) - Create a new campaign
* [create_campaigns_job](https://github.com/thetradedesk/ttd-workflows-python/blob/master/docs/sdks/campaign/README.md#create_campaigns_job) - Submit a job to create multiple new campaigns
* [update_campaigns_job](https://github.com/thetradedesk/ttd-workflows-python/blob/master/docs/sdks/campaign/README.md#update_campaigns_job) - Submit a job to update multiple campaigns
* [get_version](https://github.com/thetradedesk/ttd-workflows-python/blob/master/docs/sdks/campaign/README.md#get_version) - Get a campaign's version

### [Campaigns](https://github.com/thetradedesk/ttd-workflows-python/blob/master/docs/sdks/campaigns/README.md)

* [update](https://github.com/thetradedesk/ttd-workflows-python/blob/master/docs/sdks/campaigns/README.md#update) - Update a campaign
* [archive](https://github.com/thetradedesk/ttd-workflows-python/blob/master/docs/sdks/campaigns/README.md#archive) - Archive multiple campaigns

### [Dmp](https://github.com/thetradedesk/ttd-workflows-python/blob/master/docs/sdks/dmp/README.md)

* [get_first_party_data_job](https://github.com/thetradedesk/ttd-workflows-python/blob/master/docs/sdks/dmp/README.md#get_first_party_data_job) - Submit a job for first-party data retrieval for an advertiser
* [get_third_party_data_job](https://github.com/thetradedesk/ttd-workflows-python/blob/master/docs/sdks/dmp/README.md#get_third_party_data_job) - Submit a job for third-party data retrieval for a partner

### [GraphQLRequest](https://github.com/thetradedesk/ttd-workflows-python/blob/master/docs/sdks/graphqlrequest/README.md)

* [submit_graph_ql_request](https://github.com/thetradedesk/ttd-workflows-python/blob/master/docs/sdks/graphqlrequest/README.md#submit_graph_ql_request) - Submit a valid GraphQL query or mutation
* [submit_graph_ql_bulk_query_job](https://github.com/thetradedesk/ttd-workflows-python/blob/master/docs/sdks/graphqlrequest/README.md#submit_graph_ql_bulk_query_job) - Submit a valid bulk GraphQL query job

### [JobStatus](https://github.com/thetradedesk/ttd-workflows-python/blob/master/docs/sdks/jobstatus/README.md)

* [get_graph_ql_bulk_job_status](https://github.com/thetradedesk/ttd-workflows-python/blob/master/docs/sdks/jobstatus/README.md#get_graph_ql_bulk_job_status) - Get the status of a previously submitted GraphQL bulk job
* [get_job_status](https://github.com/thetradedesk/ttd-workflows-python/blob/master/docs/sdks/jobstatus/README.md#get_job_status) - Get the status of a previously submitted job

### [RESTRequest](https://github.com/thetradedesk/ttd-workflows-python/blob/master/docs/sdks/restrequest/README.md)

* [submit_rest_request](https://github.com/thetradedesk/ttd-workflows-python/blob/master/docs/sdks/restrequest/README.md#submit_rest_request) - Submit a valid REST request

</details>
<!-- End Available Resources and Operations [operations] -->

<!-- Start Retries [retries] -->
## Retries

Some of the endpoints in this SDK support retries. If you use the SDK without any configuration, it will fall back to the default retry strategy provided by the API. However, the default retry strategy can be overridden on a per-operation basis, or across the entire SDK.

To change the default retry strategy for a single API call, simply provide a `RetryConfig` object to the call:
```python
import os
import ttd_workflows
from ttd_workflows import Workflows
from ttd_workflows.utils import BackoffStrategy, RetryConfig


with Workflows(
    ttd_auth=os.getenv("WORKFLOWS_TTD_AUTH"),
) as workflows:

    res = workflows.ad_groups.create(request={
        "primary_input": {
            "is_enabled": False,
            "description": "twine from gosh poor safely editor astride vice lost and",
            "budget": {
                "allocation_type": ttd_workflows.AllocationType.MAXIMUM,
                "budget_in_advertiser_currency": 3786.02,
                "budget_in_impressions": 783190,
                "daily_target_in_advertiser_currency": 9747.02,
                "daily_target_in_impressions": 985999,
            },
            "base_bid_cpm_in_advertiser_currency": 3785.04,
            "max_bid_cpm_in_advertiser_currency": 7447.3,
            "audience_targeting": {
                "audience_id": {
                    "value": "<value>",
                },
                "audience_accelerator_exclusions_enabled": True,
                "audience_booster_enabled": True,
                "audience_excluder_enabled": True,
                "audience_predictor_enabled": False,
                "cross_device_vendor_list_for_audience": [
                    107263,
                ],
                "recency_exclusion_window_in_minutes": 90062,
                "target_trackable_users_enabled": True,
                "use_mc_id_as_primary": True,
            },
            "roi_goal": {
                "maximize_reach": True,
                "maximize_ltv_incremental_reach": False,
                "cpc_in_advertiser_currency": 2280.31,
                "ctr_in_percent": None,
                "nielsen_otp_in_percent": 5175.21,
                "cpa_in_advertiser_currency": 2544.37,
                "return_on_ad_spend_percent": 8201.47,
                "vcr_in_percent": 4846.08,
                "viewability_in_percent": None,
                "vcpm_in_advertiser_currency": 4649.53,
                "cpcv_in_advertiser_currency": 313.95,
                "miaozhen_otp_in_percent": 4704.1,
                "new_buyer_target_value": 287261,
            },
            "associated_bid_lists": [
                {
                    "bid_list_id": "<id>",
                    "is_enabled": False,
                    "is_default_for_dimension": True,
                },
            ],
            "creative_ids": None,
            "custom_labels": [
                "<value 1>",
                "<value 2>",
            ],
            "owned_bid_lists": [
                {
                    "name": "<value>",
                    "adjustment_type": ttd_workflows.BidListAdjustmentType.INCLUSION,
                    "resolution_type": ttd_workflows.MultipleMatchResolutionType.APPLY_MINIMUM_ADJUSTMENT,
                    "dimensions": None,
                    "bid_lines": [
                        ttd_workflows.BidLineCreateInput(
                            ad_format_id="<id>",
                            domain_fragment="<value>",
                            universal_category_taxonomy_id="<id>",
                            browser=ttd_workflows.Browser.FIREFOX,
                            browser_id=ttd_workflows.BrowserInput.WEB_VIEW,
                            carrier_id="<id>",
                            device_model_id=619516,
                            device_type=ttd_workflows.DeviceType.HOME_ASSISTANT,
                            geo_segment_id="<id>",
                            hour_of_week=196853,
                            language_id=None,
                            os_name="<value>",
                            private_contract_id="<id>",
                            recency_window_in_minutes=ttd_workflows.Int32Range(
                                min=310003,
                                max=830650,
                            ),
                            rendering_context=ttd_workflows.RenderingContext.MOBILE_OPTIMIZED_WEB,
                            supply_vendor_id="<id>",
                            temperature_bucket_in_celsius=ttd_workflows.DecimalRange(
                                min=5300.13,
                                max=6724.65,
                            ),
                            ads_txt_seller_type=ttd_workflows.AdsTxtSellerType.UNAUTHORIZED,
                            video_muted_state=ttd_workflows.VideoMutedState.SOMETIMES_AUTO_MUTED,
                            video_playback_type=ttd_workflows.VideoPlaybackType.INTERSTITIAL_SLIDER_FLOATING,
                            video_player_size=ttd_workflows.VideoPlayerSize.UNKNOWN,
                            video_quality=ttd_workflows.VideoQuality.PROSUMER,
                            video_skippability=ttd_workflows.VideoSkippability.UNKNOWN,
                            factual_proximity_target=ttd_workflows.FactualProximityTargetInput(
                                targeting_code_id=805010,
                                design_id=285917,
                            ),
                            impression_placement_value=None,
                            video_truth_score_range=ttd_workflows.DecimalRange(
                                min=None,
                                max=6170.87,
                            ),
                            video_viewability_score_range=ttd_workflows.DecimalRange(
                                min=8523.19,
                                max=694.2,
                            ),
                            display_viewability_score_range=ttd_workflows.DecimalRange(
                                min=3048.15,
                                max=8769.98,
                            ),
                            peer39_language_id="<id>",
                            double_verify_bot_avoidance_category=ttd_workflows.DoubleVerifyBotAvoidance.FRAUD_NO_ADS,
                            contextual_app_category_id="<id>",
                            publisher_id="<id>",
                            integral_viewability_category_id="<id>",
                            integral_viewability_category=ttd_workflows.IntegralViewabilityInput.IN_VIEW70,
                            integral_video_viewability_category_id="<id>",
                            integral_video_viewability_category=ttd_workflows.IntegralVideoViewabilityInput.IN_VIEW60,
                            double_verify_viewability_category=ttd_workflows.DoubleVerifyDisplayViewability.TOP50,
                            double_verify_video_viewability_category=ttd_workflows.DoubleVerifyVideoViewability.VIEWABILITY60,
                            peer39_viewability_category_id="<id>",
                            peer39_viewability_category=ttd_workflows.Peer39ViewabilityInput.TOP80,
                            video_completion_rate_score_range=ttd_workflows.DecimalRange(
                                min=2081.25,
                                max=547.05,
                            ),
                            internet_connection_input=ttd_workflows.InternetConnectionTypeInput.CELLULAR_NETWORK4_G,
                            internet_connection_type_id=ttd_workflows.InternetConnectionTypeInput.UNKNOWN,
                            internet_connection=ttd_workflows.InternetConnectionType.CELLULAR_NETWORK_UNKNOWN,
                            rtb_asia_page_quality_category=ttd_workflows.RTBAsiaViewability.BLOCK_MODERATE_AND_HIGH_RISK,
                            rtb_asia_video_page_quality_category=ttd_workflows.RTBAsiaViewability.BLOCK_MODERATE_AND_HIGH_RISK,
                            supply_path_optimization_list_id=974702,
                            market_type=ttd_workflows.MarketTypeBidList.PMP_NOT_SPECIFIED,
                            weather_condition=ttd_workflows.WeatherCondition.WIND,
                            frequency_adjustment=ttd_workflows.FrequencyAdjustmentInput(
                                counter_id="<id>",
                                times_shown=ttd_workflows.Int32Range(
                                    min=800683,
                                    max=874268,
                                ),
                            ),
                            seller_domain="<value>",
                            digital_out_of_home_venue_type_id="<id>",
                            native_placement_type=ttd_workflows.NativePlacementType.IN_FEED,
                            native_context_type=ttd_workflows.NativeContextType.ARTICLE,
                            idiosyncratic_segment=ttd_workflows.IdiosyncraticSegment.LIGHT_TV_VIEWERS2,
                            tencent_page_quality_category=ttd_workflows.TencentPageQualityInput.BLOCK_HIGH_RISK,
                            domain_class_id=659746,
                            geofence_third_party_data_and_brand=ttd_workflows.GeofenceThirdPartyDataAndBrandInput(
                                data_id=434109,
                                brand_id=None,
                            ),
                            genre_id="<id>",
                            livestream=ttd_workflows.Livestream.NOT_LIVE,
                            production_quality=ttd_workflows.ProductionQuality.UNKNOWN,
                            production_quality_id=ttd_workflows.ProductionQualityInput.PROSUMER,
                            content_rating_id="<id>",
                            content_duration=ttd_workflows.ContentDuration.BETWEEN90_AND105_MINUTES,
                            quality_score_range=ttd_workflows.DecimalRange(
                                min=3537.75,
                                max=None,
                            ),
                            atmospheric_condition=ttd_workflows.AtmosphericCondition.LOW,
                            marketplace_id="<id>",
                            audience_reach_percentage_tier=ttd_workflows.AudienceReachPercentageTier.UNKNOWN,
                            content_transparency=ttd_workflows.ContentTransparency.NON_TRANSPARENT,
                            full_referrer_url=ttd_workflows.FullReferrerURL.UNKNOWN,
                            likely_refresh_rate=ttd_workflows.LikelyRefreshRate.UNDER15,
                            rewarded=ttd_workflows.Rewarded.IS_REWARDED,
                            feed_id=254437,
                            live_event_id="<id>",
                            live_event_type_id="<id>",
                            extended_zip_code_group_segment_third_party_data_id=484608,
                            content_language_id=None,
                            ad_to_content_ratio_range=ttd_workflows.DecimalRange(
                                min=4649.53,
                                max=313.95,
                            ),
                            ads_in_view_range=ttd_workflows.DecimalRange(
                                min=4704.1,
                                max=None,
                            ),
                            bid_adjustment=9049.5,
                            volume_control_priority=ttd_workflows.VolumeControlPriority.TWO,
                            max_bid=3435.49,
                        ),
                    ],
                    "source": ttd_workflows.BidListSource.USER,
                    "associate_behavior": ttd_workflows.BidListAssociateBehavior.ASSOCIATE_AND_ENABLE,
                    "dimension_config": {
                        "geo": {
                            "location_context_type": ttd_workflows.LocationContextTypeInput.REALTIME,
                        },
                    },
                    "is_default_for_dimension": False,
                },
            ],
            "name": "<value>",
            "channel": ttd_workflows.AdGroupChannel.DISPLAY,
            "funnel_location": ttd_workflows.AdGroupFunnelLocation.CONSIDERATION,
            "market_type": ttd_workflows.MarketTypeInput.PRIVATE_MARKET_ONLY,
            "programmatic_guaranteed_private_contract_id": "<id>",
            "include_defaults_from_campaign": False,
        },
        "campaign_id": "<id>",
        "advanced_input": {
            "koa_optimization_settings": {
                "are_future_koa_features_enabled": False,
                "predictive_clearing_enabled": False,
            },
            "comscore_settings": {
                "is_enabled": False,
                "population_id": None,
                "demographic_member_ids": [
                    959580,
                    236376,
                ],
                "mobile_demographic_member_ids": [
                    664689,
                    827980,
                    21321,
                ],
            },
            "contract_targeting": {
                "allow_open_market_bidding_when_targeting_contracts": True,
            },
            "dimensional_bidding_auto_optimization_settings": [
                [],
                [],
            ],
            "is_use_clicks_as_conversions_enabled": False,
            "is_use_secondary_conversions_enabled": False,
            "nielsen_tracking_attributes": {
                "enhanced_reporting_option": ttd_workflows.EnhancedNielsenReportingOptionsInput.SITE,
                "gender": ttd_workflows.TargetingGenderInput.MALE,
                "start_age": ttd_workflows.TargetingStartAgeInput.TWENTY_FIVE,
                "end_age": ttd_workflows.TargetingEndAgeInput.SEVENTEEN,
                "countries": [
                    "<value 1>",
                    "<value 2>",
                    "<value 3>",
                ],
            },
            "new_frequency_configs": [
                {
                    "counter_name": None,
                    "frequency_cap": 375286,
                    "frequency_goal": 534735,
                    "reset_interval_in_minutes": 788122,
                },
            ],
            "inventory_targeting": {
                "deal_group_ids_to_include": [
                    "<value 1>",
                    "<value 2>",
                    "<value 3>",
                ],
                "deal_group_ids_to_exclude": [
                    "<value 1>",
                    "<value 2>",
                    "<value 3>",
                ],
                "deal_ids_to_exclude": [
                    117039,
                    278677,
                    217940,
                ],
                "deal_ids_to_include": None,
                "include_default_on_deals": True,
            },
            "is_non_decisioned": True,
            "flights": [
                {
                    "allocation_type": ttd_workflows.AllocationType.MAXIMUM,
                    "budget_in_advertiser_currency": 4070.96,
                    "budget_in_impressions": 901477,
                    "daily_target_in_advertiser_currency": 5847.35,
                    "daily_target_in_impressions": 257517,
                    "campaign_flight_id": 874887,
                },
            ],
            "caller_source": "<value>",
        },
        "validate_input_only": True,
    },
        RetryConfig("backoff", BackoffStrategy(1, 50, 1.1, 100), False))

    assert res.ad_group_payload is not None

    # Handle response
    print(res.ad_group_payload)

```

If you'd like to override the default retry strategy for all operations that support retries, you can use the `retry_config` optional parameter when initializing the SDK:
```python
import os
import ttd_workflows
from ttd_workflows import Workflows
from ttd_workflows.utils import BackoffStrategy, RetryConfig


with Workflows(
    retry_config=RetryConfig("backoff", BackoffStrategy(1, 50, 1.1, 100), False),
    ttd_auth=os.getenv("WORKFLOWS_TTD_AUTH"),
) as workflows:

    res = workflows.ad_groups.create(request={
        "primary_input": {
            "is_enabled": False,
            "description": "twine from gosh poor safely editor astride vice lost and",
            "budget": {
                "allocation_type": ttd_workflows.AllocationType.MAXIMUM,
                "budget_in_advertiser_currency": 3786.02,
                "budget_in_impressions": 783190,
                "daily_target_in_advertiser_currency": 9747.02,
                "daily_target_in_impressions": 985999,
            },
            "base_bid_cpm_in_advertiser_currency": 3785.04,
            "max_bid_cpm_in_advertiser_currency": 7447.3,
            "audience_targeting": {
                "audience_id": {
                    "value": "<value>",
                },
                "audience_accelerator_exclusions_enabled": True,
                "audience_booster_enabled": True,
                "audience_excluder_enabled": True,
                "audience_predictor_enabled": False,
                "cross_device_vendor_list_for_audience": [
                    107263,
                ],
                "recency_exclusion_window_in_minutes": 90062,
                "target_trackable_users_enabled": True,
                "use_mc_id_as_primary": True,
            },
            "roi_goal": {
                "maximize_reach": True,
                "maximize_ltv_incremental_reach": False,
                "cpc_in_advertiser_currency": 2280.31,
                "ctr_in_percent": None,
                "nielsen_otp_in_percent": 5175.21,
                "cpa_in_advertiser_currency": 2544.37,
                "return_on_ad_spend_percent": 8201.47,
                "vcr_in_percent": 4846.08,
                "viewability_in_percent": None,
                "vcpm_in_advertiser_currency": 4649.53,
                "cpcv_in_advertiser_currency": 313.95,
                "miaozhen_otp_in_percent": 4704.1,
                "new_buyer_target_value": 287261,
            },
            "associated_bid_lists": [
                {
                    "bid_list_id": "<id>",
                    "is_enabled": False,
                    "is_default_for_dimension": True,
                },
            ],
            "creative_ids": None,
            "custom_labels": [
                "<value 1>",
                "<value 2>",
            ],
            "owned_bid_lists": [
                {
                    "name": "<value>",
                    "adjustment_type": ttd_workflows.BidListAdjustmentType.INCLUSION,
                    "resolution_type": ttd_workflows.MultipleMatchResolutionType.APPLY_MINIMUM_ADJUSTMENT,
                    "dimensions": None,
                    "bid_lines": [
                        ttd_workflows.BidLineCreateInput(
                            ad_format_id="<id>",
                            domain_fragment="<value>",
                            universal_category_taxonomy_id="<id>",
                            browser=ttd_workflows.Browser.FIREFOX,
                            browser_id=ttd_workflows.BrowserInput.WEB_VIEW,
                            carrier_id="<id>",
                            device_model_id=619516,
                            device_type=ttd_workflows.DeviceType.HOME_ASSISTANT,
                            geo_segment_id="<id>",
                            hour_of_week=196853,
                            language_id=None,
                            os_name="<value>",
                            private_contract_id="<id>",
                            recency_window_in_minutes=ttd_workflows.Int32Range(
                                min=310003,
                                max=830650,
                            ),
                            rendering_context=ttd_workflows.RenderingContext.MOBILE_OPTIMIZED_WEB,
                            supply_vendor_id="<id>",
                            temperature_bucket_in_celsius=ttd_workflows.DecimalRange(
                                min=5300.13,
                                max=6724.65,
                            ),
                            ads_txt_seller_type=ttd_workflows.AdsTxtSellerType.UNAUTHORIZED,
                            video_muted_state=ttd_workflows.VideoMutedState.SOMETIMES_AUTO_MUTED,
                            video_playback_type=ttd_workflows.VideoPlaybackType.INTERSTITIAL_SLIDER_FLOATING,
                            video_player_size=ttd_workflows.VideoPlayerSize.UNKNOWN,
                            video_quality=ttd_workflows.VideoQuality.PROSUMER,
                            video_skippability=ttd_workflows.VideoSkippability.UNKNOWN,
                            factual_proximity_target=ttd_workflows.FactualProximityTargetInput(
                                targeting_code_id=805010,
                                design_id=285917,
                            ),
                            impression_placement_value=None,
                            video_truth_score_range=ttd_workflows.DecimalRange(
                                min=None,
                                max=6170.87,
                            ),
                            video_viewability_score_range=ttd_workflows.DecimalRange(
                                min=8523.19,
                                max=694.2,
                            ),
                            display_viewability_score_range=ttd_workflows.DecimalRange(
                                min=3048.15,
                                max=8769.98,
                            ),
                            peer39_language_id="<id>",
                            double_verify_bot_avoidance_category=ttd_workflows.DoubleVerifyBotAvoidance.FRAUD_NO_ADS,
                            contextual_app_category_id="<id>",
                            publisher_id="<id>",
                            integral_viewability_category_id="<id>",
                            integral_viewability_category=ttd_workflows.IntegralViewabilityInput.IN_VIEW70,
                            integral_video_viewability_category_id="<id>",
                            integral_video_viewability_category=ttd_workflows.IntegralVideoViewabilityInput.IN_VIEW60,
                            double_verify_viewability_category=ttd_workflows.DoubleVerifyDisplayViewability.TOP50,
                            double_verify_video_viewability_category=ttd_workflows.DoubleVerifyVideoViewability.VIEWABILITY60,
                            peer39_viewability_category_id="<id>",
                            peer39_viewability_category=ttd_workflows.Peer39ViewabilityInput.TOP80,
                            video_completion_rate_score_range=ttd_workflows.DecimalRange(
                                min=2081.25,
                                max=547.05,
                            ),
                            internet_connection_input=ttd_workflows.InternetConnectionTypeInput.CELLULAR_NETWORK4_G,
                            internet_connection_type_id=ttd_workflows.InternetConnectionTypeInput.UNKNOWN,
                            internet_connection=ttd_workflows.InternetConnectionType.CELLULAR_NETWORK_UNKNOWN,
                            rtb_asia_page_quality_category=ttd_workflows.RTBAsiaViewability.BLOCK_MODERATE_AND_HIGH_RISK,
                            rtb_asia_video_page_quality_category=ttd_workflows.RTBAsiaViewability.BLOCK_MODERATE_AND_HIGH_RISK,
                            supply_path_optimization_list_id=974702,
                            market_type=ttd_workflows.MarketTypeBidList.PMP_NOT_SPECIFIED,
                            weather_condition=ttd_workflows.WeatherCondition.WIND,
                            frequency_adjustment=ttd_workflows.FrequencyAdjustmentInput(
                                counter_id="<id>",
                                times_shown=ttd_workflows.Int32Range(
                                    min=800683,
                                    max=874268,
                                ),
                            ),
                            seller_domain="<value>",
                            digital_out_of_home_venue_type_id="<id>",
                            native_placement_type=ttd_workflows.NativePlacementType.IN_FEED,
                            native_context_type=ttd_workflows.NativeContextType.ARTICLE,
                            idiosyncratic_segment=ttd_workflows.IdiosyncraticSegment.LIGHT_TV_VIEWERS2,
                            tencent_page_quality_category=ttd_workflows.TencentPageQualityInput.BLOCK_HIGH_RISK,
                            domain_class_id=659746,
                            geofence_third_party_data_and_brand=ttd_workflows.GeofenceThirdPartyDataAndBrandInput(
                                data_id=434109,
                                brand_id=None,
                            ),
                            genre_id="<id>",
                            livestream=ttd_workflows.Livestream.NOT_LIVE,
                            production_quality=ttd_workflows.ProductionQuality.UNKNOWN,
                            production_quality_id=ttd_workflows.ProductionQualityInput.PROSUMER,
                            content_rating_id="<id>",
                            content_duration=ttd_workflows.ContentDuration.BETWEEN90_AND105_MINUTES,
                            quality_score_range=ttd_workflows.DecimalRange(
                                min=3537.75,
                                max=None,
                            ),
                            atmospheric_condition=ttd_workflows.AtmosphericCondition.LOW,
                            marketplace_id="<id>",
                            audience_reach_percentage_tier=ttd_workflows.AudienceReachPercentageTier.UNKNOWN,
                            content_transparency=ttd_workflows.ContentTransparency.NON_TRANSPARENT,
                            full_referrer_url=ttd_workflows.FullReferrerURL.UNKNOWN,
                            likely_refresh_rate=ttd_workflows.LikelyRefreshRate.UNDER15,
                            rewarded=ttd_workflows.Rewarded.IS_REWARDED,
                            feed_id=254437,
                            live_event_id="<id>",
                            live_event_type_id="<id>",
                            extended_zip_code_group_segment_third_party_data_id=484608,
                            content_language_id=None,
                            ad_to_content_ratio_range=ttd_workflows.DecimalRange(
                                min=4649.53,
                                max=313.95,
                            ),
                            ads_in_view_range=ttd_workflows.DecimalRange(
                                min=4704.1,
                                max=None,
                            ),
                            bid_adjustment=9049.5,
                            volume_control_priority=ttd_workflows.VolumeControlPriority.TWO,
                            max_bid=3435.49,
                        ),
                    ],
                    "source": ttd_workflows.BidListSource.USER,
                    "associate_behavior": ttd_workflows.BidListAssociateBehavior.ASSOCIATE_AND_ENABLE,
                    "dimension_config": {
                        "geo": {
                            "location_context_type": ttd_workflows.LocationContextTypeInput.REALTIME,
                        },
                    },
                    "is_default_for_dimension": False,
                },
            ],
            "name": "<value>",
            "channel": ttd_workflows.AdGroupChannel.DISPLAY,
            "funnel_location": ttd_workflows.AdGroupFunnelLocation.CONSIDERATION,
            "market_type": ttd_workflows.MarketTypeInput.PRIVATE_MARKET_ONLY,
            "programmatic_guaranteed_private_contract_id": "<id>",
            "include_defaults_from_campaign": False,
        },
        "campaign_id": "<id>",
        "advanced_input": {
            "koa_optimization_settings": {
                "are_future_koa_features_enabled": False,
                "predictive_clearing_enabled": False,
            },
            "comscore_settings": {
                "is_enabled": False,
                "population_id": None,
                "demographic_member_ids": [
                    959580,
                    236376,
                ],
                "mobile_demographic_member_ids": [
                    664689,
                    827980,
                    21321,
                ],
            },
            "contract_targeting": {
                "allow_open_market_bidding_when_targeting_contracts": True,
            },
            "dimensional_bidding_auto_optimization_settings": [
                [],
                [],
            ],
            "is_use_clicks_as_conversions_enabled": False,
            "is_use_secondary_conversions_enabled": False,
            "nielsen_tracking_attributes": {
                "enhanced_reporting_option": ttd_workflows.EnhancedNielsenReportingOptionsInput.SITE,
                "gender": ttd_workflows.TargetingGenderInput.MALE,
                "start_age": ttd_workflows.TargetingStartAgeInput.TWENTY_FIVE,
                "end_age": ttd_workflows.TargetingEndAgeInput.SEVENTEEN,
                "countries": [
                    "<value 1>",
                    "<value 2>",
                    "<value 3>",
                ],
            },
            "new_frequency_configs": [
                {
                    "counter_name": None,
                    "frequency_cap": 375286,
                    "frequency_goal": 534735,
                    "reset_interval_in_minutes": 788122,
                },
            ],
            "inventory_targeting": {
                "deal_group_ids_to_include": [
                    "<value 1>",
                    "<value 2>",
                    "<value 3>",
                ],
                "deal_group_ids_to_exclude": [
                    "<value 1>",
                    "<value 2>",
                    "<value 3>",
                ],
                "deal_ids_to_exclude": [
                    117039,
                    278677,
                    217940,
                ],
                "deal_ids_to_include": None,
                "include_default_on_deals": True,
            },
            "is_non_decisioned": True,
            "flights": [
                {
                    "allocation_type": ttd_workflows.AllocationType.MAXIMUM,
                    "budget_in_advertiser_currency": 4070.96,
                    "budget_in_impressions": 901477,
                    "daily_target_in_advertiser_currency": 5847.35,
                    "daily_target_in_impressions": 257517,
                    "campaign_flight_id": 874887,
                },
            ],
            "caller_source": "<value>",
        },
        "validate_input_only": True,
    })

    assert res.ad_group_payload is not None

    # Handle response
    print(res.ad_group_payload)

```
<!-- End Retries [retries] -->

<!-- Start Error Handling [errors] -->
## Error Handling

[`WorkflowsError`](https://github.com/thetradedesk/ttd-workflows-python/blob/master/./src/ttd_workflows/models/workflowserror.py) is the base class for all HTTP error responses. It has the following properties:

| Property           | Type             | Description                                                                             |
| ------------------ | ---------------- | --------------------------------------------------------------------------------------- |
| `err.message`      | `str`            | Error message                                                                           |
| `err.status_code`  | `int`            | HTTP response status code eg `404`                                                      |
| `err.headers`      | `httpx.Headers`  | HTTP response headers                                                                   |
| `err.body`         | `str`            | HTTP body. Can be empty string if no body is returned.                                  |
| `err.raw_response` | `httpx.Response` | Raw HTTP response                                                                       |
| `err.data`         |                  | Optional. Some errors may contain structured data. [See Error Classes](https://github.com/thetradedesk/ttd-workflows-python/blob/master/#error-classes). |

### Example
```python
import os
import ttd_workflows
from ttd_workflows import Workflows, models


with Workflows(
    ttd_auth=os.getenv("WORKFLOWS_TTD_AUTH"),
) as workflows:
    res = None
    try:

        res = workflows.ad_groups.create(request={
            "primary_input": {
                "is_enabled": False,
                "description": "twine from gosh poor safely editor astride vice lost and",
                "budget": {
                    "allocation_type": ttd_workflows.AllocationType.MAXIMUM,
                    "budget_in_advertiser_currency": 3786.02,
                    "budget_in_impressions": 783190,
                    "daily_target_in_advertiser_currency": 9747.02,
                    "daily_target_in_impressions": 985999,
                },
                "base_bid_cpm_in_advertiser_currency": 3785.04,
                "max_bid_cpm_in_advertiser_currency": 7447.3,
                "audience_targeting": {
                    "audience_id": {
                        "value": "<value>",
                    },
                    "audience_accelerator_exclusions_enabled": True,
                    "audience_booster_enabled": True,
                    "audience_excluder_enabled": True,
                    "audience_predictor_enabled": False,
                    "cross_device_vendor_list_for_audience": [
                        107263,
                    ],
                    "recency_exclusion_window_in_minutes": 90062,
                    "target_trackable_users_enabled": True,
                    "use_mc_id_as_primary": True,
                },
                "roi_goal": {
                    "maximize_reach": True,
                    "maximize_ltv_incremental_reach": False,
                    "cpc_in_advertiser_currency": 2280.31,
                    "ctr_in_percent": None,
                    "nielsen_otp_in_percent": 5175.21,
                    "cpa_in_advertiser_currency": 2544.37,
                    "return_on_ad_spend_percent": 8201.47,
                    "vcr_in_percent": 4846.08,
                    "viewability_in_percent": None,
                    "vcpm_in_advertiser_currency": 4649.53,
                    "cpcv_in_advertiser_currency": 313.95,
                    "miaozhen_otp_in_percent": 4704.1,
                    "new_buyer_target_value": 287261,
                },
                "associated_bid_lists": [
                    {
                        "bid_list_id": "<id>",
                        "is_enabled": False,
                        "is_default_for_dimension": True,
                    },
                ],
                "creative_ids": None,
                "custom_labels": [
                    "<value 1>",
                    "<value 2>",
                ],
                "owned_bid_lists": [
                    {
                        "name": "<value>",
                        "adjustment_type": ttd_workflows.BidListAdjustmentType.INCLUSION,
                        "resolution_type": ttd_workflows.MultipleMatchResolutionType.APPLY_MINIMUM_ADJUSTMENT,
                        "dimensions": None,
                        "bid_lines": [
                            ttd_workflows.BidLineCreateInput(
                                ad_format_id="<id>",
                                domain_fragment="<value>",
                                universal_category_taxonomy_id="<id>",
                                browser=ttd_workflows.Browser.FIREFOX,
                                browser_id=ttd_workflows.BrowserInput.WEB_VIEW,
                                carrier_id="<id>",
                                device_model_id=619516,
                                device_type=ttd_workflows.DeviceType.HOME_ASSISTANT,
                                geo_segment_id="<id>",
                                hour_of_week=196853,
                                language_id=None,
                                os_name="<value>",
                                private_contract_id="<id>",
                                recency_window_in_minutes=ttd_workflows.Int32Range(
                                    min=310003,
                                    max=830650,
                                ),
                                rendering_context=ttd_workflows.RenderingContext.MOBILE_OPTIMIZED_WEB,
                                supply_vendor_id="<id>",
                                temperature_bucket_in_celsius=ttd_workflows.DecimalRange(
                                    min=5300.13,
                                    max=6724.65,
                                ),
                                ads_txt_seller_type=ttd_workflows.AdsTxtSellerType.UNAUTHORIZED,
                                video_muted_state=ttd_workflows.VideoMutedState.SOMETIMES_AUTO_MUTED,
                                video_playback_type=ttd_workflows.VideoPlaybackType.INTERSTITIAL_SLIDER_FLOATING,
                                video_player_size=ttd_workflows.VideoPlayerSize.UNKNOWN,
                                video_quality=ttd_workflows.VideoQuality.PROSUMER,
                                video_skippability=ttd_workflows.VideoSkippability.UNKNOWN,
                                factual_proximity_target=ttd_workflows.FactualProximityTargetInput(
                                    targeting_code_id=805010,
                                    design_id=285917,
                                ),
                                impression_placement_value=None,
                                video_truth_score_range=ttd_workflows.DecimalRange(
                                    min=None,
                                    max=6170.87,
                                ),
                                video_viewability_score_range=ttd_workflows.DecimalRange(
                                    min=8523.19,
                                    max=694.2,
                                ),
                                display_viewability_score_range=ttd_workflows.DecimalRange(
                                    min=3048.15,
                                    max=8769.98,
                                ),
                                peer39_language_id="<id>",
                                double_verify_bot_avoidance_category=ttd_workflows.DoubleVerifyBotAvoidance.FRAUD_NO_ADS,
                                contextual_app_category_id="<id>",
                                publisher_id="<id>",
                                integral_viewability_category_id="<id>",
                                integral_viewability_category=ttd_workflows.IntegralViewabilityInput.IN_VIEW70,
                                integral_video_viewability_category_id="<id>",
                                integral_video_viewability_category=ttd_workflows.IntegralVideoViewabilityInput.IN_VIEW60,
                                double_verify_viewability_category=ttd_workflows.DoubleVerifyDisplayViewability.TOP50,
                                double_verify_video_viewability_category=ttd_workflows.DoubleVerifyVideoViewability.VIEWABILITY60,
                                peer39_viewability_category_id="<id>",
                                peer39_viewability_category=ttd_workflows.Peer39ViewabilityInput.TOP80,
                                video_completion_rate_score_range=ttd_workflows.DecimalRange(
                                    min=2081.25,
                                    max=547.05,
                                ),
                                internet_connection_input=ttd_workflows.InternetConnectionTypeInput.CELLULAR_NETWORK4_G,
                                internet_connection_type_id=ttd_workflows.InternetConnectionTypeInput.UNKNOWN,
                                internet_connection=ttd_workflows.InternetConnectionType.CELLULAR_NETWORK_UNKNOWN,
                                rtb_asia_page_quality_category=ttd_workflows.RTBAsiaViewability.BLOCK_MODERATE_AND_HIGH_RISK,
                                rtb_asia_video_page_quality_category=ttd_workflows.RTBAsiaViewability.BLOCK_MODERATE_AND_HIGH_RISK,
                                supply_path_optimization_list_id=974702,
                                market_type=ttd_workflows.MarketTypeBidList.PMP_NOT_SPECIFIED,
                                weather_condition=ttd_workflows.WeatherCondition.WIND,
                                frequency_adjustment=ttd_workflows.FrequencyAdjustmentInput(
                                    counter_id="<id>",
                                    times_shown=ttd_workflows.Int32Range(
                                        min=800683,
                                        max=874268,
                                    ),
                                ),
                                seller_domain="<value>",
                                digital_out_of_home_venue_type_id="<id>",
                                native_placement_type=ttd_workflows.NativePlacementType.IN_FEED,
                                native_context_type=ttd_workflows.NativeContextType.ARTICLE,
                                idiosyncratic_segment=ttd_workflows.IdiosyncraticSegment.LIGHT_TV_VIEWERS2,
                                tencent_page_quality_category=ttd_workflows.TencentPageQualityInput.BLOCK_HIGH_RISK,
                                domain_class_id=659746,
                                geofence_third_party_data_and_brand=ttd_workflows.GeofenceThirdPartyDataAndBrandInput(
                                    data_id=434109,
                                    brand_id=None,
                                ),
                                genre_id="<id>",
                                livestream=ttd_workflows.Livestream.NOT_LIVE,
                                production_quality=ttd_workflows.ProductionQuality.UNKNOWN,
                                production_quality_id=ttd_workflows.ProductionQualityInput.PROSUMER,
                                content_rating_id="<id>",
                                content_duration=ttd_workflows.ContentDuration.BETWEEN90_AND105_MINUTES,
                                quality_score_range=ttd_workflows.DecimalRange(
                                    min=3537.75,
                                    max=None,
                                ),
                                atmospheric_condition=ttd_workflows.AtmosphericCondition.LOW,
                                marketplace_id="<id>",
                                audience_reach_percentage_tier=ttd_workflows.AudienceReachPercentageTier.UNKNOWN,
                                content_transparency=ttd_workflows.ContentTransparency.NON_TRANSPARENT,
                                full_referrer_url=ttd_workflows.FullReferrerURL.UNKNOWN,
                                likely_refresh_rate=ttd_workflows.LikelyRefreshRate.UNDER15,
                                rewarded=ttd_workflows.Rewarded.IS_REWARDED,
                                feed_id=254437,
                                live_event_id="<id>",
                                live_event_type_id="<id>",
                                extended_zip_code_group_segment_third_party_data_id=484608,
                                content_language_id=None,
                                ad_to_content_ratio_range=ttd_workflows.DecimalRange(
                                    min=4649.53,
                                    max=313.95,
                                ),
                                ads_in_view_range=ttd_workflows.DecimalRange(
                                    min=4704.1,
                                    max=None,
                                ),
                                bid_adjustment=9049.5,
                                volume_control_priority=ttd_workflows.VolumeControlPriority.TWO,
                                max_bid=3435.49,
                            ),
                        ],
                        "source": ttd_workflows.BidListSource.USER,
                        "associate_behavior": ttd_workflows.BidListAssociateBehavior.ASSOCIATE_AND_ENABLE,
                        "dimension_config": {
                            "geo": {
                                "location_context_type": ttd_workflows.LocationContextTypeInput.REALTIME,
                            },
                        },
                        "is_default_for_dimension": False,
                    },
                ],
                "name": "<value>",
                "channel": ttd_workflows.AdGroupChannel.DISPLAY,
                "funnel_location": ttd_workflows.AdGroupFunnelLocation.CONSIDERATION,
                "market_type": ttd_workflows.MarketTypeInput.PRIVATE_MARKET_ONLY,
                "programmatic_guaranteed_private_contract_id": "<id>",
                "include_defaults_from_campaign": False,
            },
            "campaign_id": "<id>",
            "advanced_input": {
                "koa_optimization_settings": {
                    "are_future_koa_features_enabled": False,
                    "predictive_clearing_enabled": False,
                },
                "comscore_settings": {
                    "is_enabled": False,
                    "population_id": None,
                    "demographic_member_ids": [
                        959580,
                        236376,
                    ],
                    "mobile_demographic_member_ids": [
                        664689,
                        827980,
                        21321,
                    ],
                },
                "contract_targeting": {
                    "allow_open_market_bidding_when_targeting_contracts": True,
                },
                "dimensional_bidding_auto_optimization_settings": [
                    [],
                    [],
                ],
                "is_use_clicks_as_conversions_enabled": False,
                "is_use_secondary_conversions_enabled": False,
                "nielsen_tracking_attributes": {
                    "enhanced_reporting_option": ttd_workflows.EnhancedNielsenReportingOptionsInput.SITE,
                    "gender": ttd_workflows.TargetingGenderInput.MALE,
                    "start_age": ttd_workflows.TargetingStartAgeInput.TWENTY_FIVE,
                    "end_age": ttd_workflows.TargetingEndAgeInput.SEVENTEEN,
                    "countries": [
                        "<value 1>",
                        "<value 2>",
                        "<value 3>",
                    ],
                },
                "new_frequency_configs": [
                    {
                        "counter_name": None,
                        "frequency_cap": 375286,
                        "frequency_goal": 534735,
                        "reset_interval_in_minutes": 788122,
                    },
                ],
                "inventory_targeting": {
                    "deal_group_ids_to_include": [
                        "<value 1>",
                        "<value 2>",
                        "<value 3>",
                    ],
                    "deal_group_ids_to_exclude": [
                        "<value 1>",
                        "<value 2>",
                        "<value 3>",
                    ],
                    "deal_ids_to_exclude": [
                        117039,
                        278677,
                        217940,
                    ],
                    "deal_ids_to_include": None,
                    "include_default_on_deals": True,
                },
                "is_non_decisioned": True,
                "flights": [
                    {
                        "allocation_type": ttd_workflows.AllocationType.MAXIMUM,
                        "budget_in_advertiser_currency": 4070.96,
                        "budget_in_impressions": 901477,
                        "daily_target_in_advertiser_currency": 5847.35,
                        "daily_target_in_impressions": 257517,
                        "campaign_flight_id": 874887,
                    },
                ],
                "caller_source": "<value>",
            },
            "validate_input_only": True,
        })

        assert res.ad_group_payload is not None

        # Handle response
        print(res.ad_group_payload)


    except models.WorkflowsError as e:
        # The base class for HTTP error responses
        print(e.message)
        print(e.status_code)
        print(e.body)
        print(e.headers)
        print(e.raw_response)

        # Depending on the method different errors may be thrown
        if isinstance(e, models.ProblemDetailsError):
            print(e.data.type)  # OptionalNullable[str]
            print(e.data.title)  # OptionalNullable[str]
            print(e.data.status)  # OptionalNullable[int]
            print(e.data.detail)  # OptionalNullable[str]
            print(e.data.instance)  # OptionalNullable[str]
```

### Error Classes
**Primary errors:**
* [`WorkflowsError`](https://github.com/thetradedesk/ttd-workflows-python/blob/master/./src/ttd_workflows/models/workflowserror.py): The base class for HTTP error responses.
  * [`ProblemDetailsError`](https://github.com/thetradedesk/ttd-workflows-python/blob/master/./src/ttd_workflows/models/problemdetailserror.py): Bad Request.

<details><summary>Less common errors (5)</summary>

<br />

**Network errors:**
* [`httpx.RequestError`](https://www.python-httpx.org/exceptions/#httpx.RequestError): Base class for request errors.
    * [`httpx.ConnectError`](https://www.python-httpx.org/exceptions/#httpx.ConnectError): HTTP client was unable to make a request to a server.
    * [`httpx.TimeoutException`](https://www.python-httpx.org/exceptions/#httpx.TimeoutException): HTTP request timed out.


**Inherit from [`WorkflowsError`](https://github.com/thetradedesk/ttd-workflows-python/blob/master/./src/ttd_workflows/models/workflowserror.py)**:
* [`ResponseValidationError`](https://github.com/thetradedesk/ttd-workflows-python/blob/master/./src/ttd_workflows/models/responsevalidationerror.py): Type mismatch between the response data and the expected Pydantic model. Provides access to the Pydantic validation error via the `cause` attribute.

</details>
<!-- End Error Handling [errors] -->

<!-- Start Server Selection [server] -->
## Server Selection

### Select Server by Name

You can override the default server globally by passing a server name to the `server: str` optional parameter when initializing the SDK client instance. The selected server will then be used as the default on the operations that use it. This table lists the names associated with the available servers:

| Name      | Server                                          | Description                          |
| --------- | ----------------------------------------------- | ------------------------------------ |
| `prod`    | `https://api.thetradedesk.com/workflows`        | The production environment.          |
| `sandbox` | `https://ext-api.sb.thetradedesk.com/workflows` | The sandbox environment for testing. |

#### Example

```python
import os
import ttd_workflows
from ttd_workflows import Workflows


with Workflows(
    server="prod",
    ttd_auth=os.getenv("WORKFLOWS_TTD_AUTH"),
) as workflows:

    res = workflows.ad_groups.create(request={
        "primary_input": {
            "is_enabled": False,
            "description": "twine from gosh poor safely editor astride vice lost and",
            "budget": {
                "allocation_type": ttd_workflows.AllocationType.MAXIMUM,
                "budget_in_advertiser_currency": 3786.02,
                "budget_in_impressions": 783190,
                "daily_target_in_advertiser_currency": 9747.02,
                "daily_target_in_impressions": 985999,
            },
            "base_bid_cpm_in_advertiser_currency": 3785.04,
            "max_bid_cpm_in_advertiser_currency": 7447.3,
            "audience_targeting": {
                "audience_id": {
                    "value": "<value>",
                },
                "audience_accelerator_exclusions_enabled": True,
                "audience_booster_enabled": True,
                "audience_excluder_enabled": True,
                "audience_predictor_enabled": False,
                "cross_device_vendor_list_for_audience": [
                    107263,
                ],
                "recency_exclusion_window_in_minutes": 90062,
                "target_trackable_users_enabled": True,
                "use_mc_id_as_primary": True,
            },
            "roi_goal": {
                "maximize_reach": True,
                "maximize_ltv_incremental_reach": False,
                "cpc_in_advertiser_currency": 2280.31,
                "ctr_in_percent": None,
                "nielsen_otp_in_percent": 5175.21,
                "cpa_in_advertiser_currency": 2544.37,
                "return_on_ad_spend_percent": 8201.47,
                "vcr_in_percent": 4846.08,
                "viewability_in_percent": None,
                "vcpm_in_advertiser_currency": 4649.53,
                "cpcv_in_advertiser_currency": 313.95,
                "miaozhen_otp_in_percent": 4704.1,
                "new_buyer_target_value": 287261,
            },
            "associated_bid_lists": [
                {
                    "bid_list_id": "<id>",
                    "is_enabled": False,
                    "is_default_for_dimension": True,
                },
            ],
            "creative_ids": None,
            "custom_labels": [
                "<value 1>",
                "<value 2>",
            ],
            "owned_bid_lists": [
                {
                    "name": "<value>",
                    "adjustment_type": ttd_workflows.BidListAdjustmentType.INCLUSION,
                    "resolution_type": ttd_workflows.MultipleMatchResolutionType.APPLY_MINIMUM_ADJUSTMENT,
                    "dimensions": None,
                    "bid_lines": [
                        ttd_workflows.BidLineCreateInput(
                            ad_format_id="<id>",
                            domain_fragment="<value>",
                            universal_category_taxonomy_id="<id>",
                            browser=ttd_workflows.Browser.FIREFOX,
                            browser_id=ttd_workflows.BrowserInput.WEB_VIEW,
                            carrier_id="<id>",
                            device_model_id=619516,
                            device_type=ttd_workflows.DeviceType.HOME_ASSISTANT,
                            geo_segment_id="<id>",
                            hour_of_week=196853,
                            language_id=None,
                            os_name="<value>",
                            private_contract_id="<id>",
                            recency_window_in_minutes=ttd_workflows.Int32Range(
                                min=310003,
                                max=830650,
                            ),
                            rendering_context=ttd_workflows.RenderingContext.MOBILE_OPTIMIZED_WEB,
                            supply_vendor_id="<id>",
                            temperature_bucket_in_celsius=ttd_workflows.DecimalRange(
                                min=5300.13,
                                max=6724.65,
                            ),
                            ads_txt_seller_type=ttd_workflows.AdsTxtSellerType.UNAUTHORIZED,
                            video_muted_state=ttd_workflows.VideoMutedState.SOMETIMES_AUTO_MUTED,
                            video_playback_type=ttd_workflows.VideoPlaybackType.INTERSTITIAL_SLIDER_FLOATING,
                            video_player_size=ttd_workflows.VideoPlayerSize.UNKNOWN,
                            video_quality=ttd_workflows.VideoQuality.PROSUMER,
                            video_skippability=ttd_workflows.VideoSkippability.UNKNOWN,
                            factual_proximity_target=ttd_workflows.FactualProximityTargetInput(
                                targeting_code_id=805010,
                                design_id=285917,
                            ),
                            impression_placement_value=None,
                            video_truth_score_range=ttd_workflows.DecimalRange(
                                min=None,
                                max=6170.87,
                            ),
                            video_viewability_score_range=ttd_workflows.DecimalRange(
                                min=8523.19,
                                max=694.2,
                            ),
                            display_viewability_score_range=ttd_workflows.DecimalRange(
                                min=3048.15,
                                max=8769.98,
                            ),
                            peer39_language_id="<id>",
                            double_verify_bot_avoidance_category=ttd_workflows.DoubleVerifyBotAvoidance.FRAUD_NO_ADS,
                            contextual_app_category_id="<id>",
                            publisher_id="<id>",
                            integral_viewability_category_id="<id>",
                            integral_viewability_category=ttd_workflows.IntegralViewabilityInput.IN_VIEW70,
                            integral_video_viewability_category_id="<id>",
                            integral_video_viewability_category=ttd_workflows.IntegralVideoViewabilityInput.IN_VIEW60,
                            double_verify_viewability_category=ttd_workflows.DoubleVerifyDisplayViewability.TOP50,
                            double_verify_video_viewability_category=ttd_workflows.DoubleVerifyVideoViewability.VIEWABILITY60,
                            peer39_viewability_category_id="<id>",
                            peer39_viewability_category=ttd_workflows.Peer39ViewabilityInput.TOP80,
                            video_completion_rate_score_range=ttd_workflows.DecimalRange(
                                min=2081.25,
                                max=547.05,
                            ),
                            internet_connection_input=ttd_workflows.InternetConnectionTypeInput.CELLULAR_NETWORK4_G,
                            internet_connection_type_id=ttd_workflows.InternetConnectionTypeInput.UNKNOWN,
                            internet_connection=ttd_workflows.InternetConnectionType.CELLULAR_NETWORK_UNKNOWN,
                            rtb_asia_page_quality_category=ttd_workflows.RTBAsiaViewability.BLOCK_MODERATE_AND_HIGH_RISK,
                            rtb_asia_video_page_quality_category=ttd_workflows.RTBAsiaViewability.BLOCK_MODERATE_AND_HIGH_RISK,
                            supply_path_optimization_list_id=974702,
                            market_type=ttd_workflows.MarketTypeBidList.PMP_NOT_SPECIFIED,
                            weather_condition=ttd_workflows.WeatherCondition.WIND,
                            frequency_adjustment=ttd_workflows.FrequencyAdjustmentInput(
                                counter_id="<id>",
                                times_shown=ttd_workflows.Int32Range(
                                    min=800683,
                                    max=874268,
                                ),
                            ),
                            seller_domain="<value>",
                            digital_out_of_home_venue_type_id="<id>",
                            native_placement_type=ttd_workflows.NativePlacementType.IN_FEED,
                            native_context_type=ttd_workflows.NativeContextType.ARTICLE,
                            idiosyncratic_segment=ttd_workflows.IdiosyncraticSegment.LIGHT_TV_VIEWERS2,
                            tencent_page_quality_category=ttd_workflows.TencentPageQualityInput.BLOCK_HIGH_RISK,
                            domain_class_id=659746,
                            geofence_third_party_data_and_brand=ttd_workflows.GeofenceThirdPartyDataAndBrandInput(
                                data_id=434109,
                                brand_id=None,
                            ),
                            genre_id="<id>",
                            livestream=ttd_workflows.Livestream.NOT_LIVE,
                            production_quality=ttd_workflows.ProductionQuality.UNKNOWN,
                            production_quality_id=ttd_workflows.ProductionQualityInput.PROSUMER,
                            content_rating_id="<id>",
                            content_duration=ttd_workflows.ContentDuration.BETWEEN90_AND105_MINUTES,
                            quality_score_range=ttd_workflows.DecimalRange(
                                min=3537.75,
                                max=None,
                            ),
                            atmospheric_condition=ttd_workflows.AtmosphericCondition.LOW,
                            marketplace_id="<id>",
                            audience_reach_percentage_tier=ttd_workflows.AudienceReachPercentageTier.UNKNOWN,
                            content_transparency=ttd_workflows.ContentTransparency.NON_TRANSPARENT,
                            full_referrer_url=ttd_workflows.FullReferrerURL.UNKNOWN,
                            likely_refresh_rate=ttd_workflows.LikelyRefreshRate.UNDER15,
                            rewarded=ttd_workflows.Rewarded.IS_REWARDED,
                            feed_id=254437,
                            live_event_id="<id>",
                            live_event_type_id="<id>",
                            extended_zip_code_group_segment_third_party_data_id=484608,
                            content_language_id=None,
                            ad_to_content_ratio_range=ttd_workflows.DecimalRange(
                                min=4649.53,
                                max=313.95,
                            ),
                            ads_in_view_range=ttd_workflows.DecimalRange(
                                min=4704.1,
                                max=None,
                            ),
                            bid_adjustment=9049.5,
                            volume_control_priority=ttd_workflows.VolumeControlPriority.TWO,
                            max_bid=3435.49,
                        ),
                    ],
                    "source": ttd_workflows.BidListSource.USER,
                    "associate_behavior": ttd_workflows.BidListAssociateBehavior.ASSOCIATE_AND_ENABLE,
                    "dimension_config": {
                        "geo": {
                            "location_context_type": ttd_workflows.LocationContextTypeInput.REALTIME,
                        },
                    },
                    "is_default_for_dimension": False,
                },
            ],
            "name": "<value>",
            "channel": ttd_workflows.AdGroupChannel.DISPLAY,
            "funnel_location": ttd_workflows.AdGroupFunnelLocation.CONSIDERATION,
            "market_type": ttd_workflows.MarketTypeInput.PRIVATE_MARKET_ONLY,
            "programmatic_guaranteed_private_contract_id": "<id>",
            "include_defaults_from_campaign": False,
        },
        "campaign_id": "<id>",
        "advanced_input": {
            "koa_optimization_settings": {
                "are_future_koa_features_enabled": False,
                "predictive_clearing_enabled": False,
            },
            "comscore_settings": {
                "is_enabled": False,
                "population_id": None,
                "demographic_member_ids": [
                    959580,
                    236376,
                ],
                "mobile_demographic_member_ids": [
                    664689,
                    827980,
                    21321,
                ],
            },
            "contract_targeting": {
                "allow_open_market_bidding_when_targeting_contracts": True,
            },
            "dimensional_bidding_auto_optimization_settings": [
                [],
                [],
            ],
            "is_use_clicks_as_conversions_enabled": False,
            "is_use_secondary_conversions_enabled": False,
            "nielsen_tracking_attributes": {
                "enhanced_reporting_option": ttd_workflows.EnhancedNielsenReportingOptionsInput.SITE,
                "gender": ttd_workflows.TargetingGenderInput.MALE,
                "start_age": ttd_workflows.TargetingStartAgeInput.TWENTY_FIVE,
                "end_age": ttd_workflows.TargetingEndAgeInput.SEVENTEEN,
                "countries": [
                    "<value 1>",
                    "<value 2>",
                    "<value 3>",
                ],
            },
            "new_frequency_configs": [
                {
                    "counter_name": None,
                    "frequency_cap": 375286,
                    "frequency_goal": 534735,
                    "reset_interval_in_minutes": 788122,
                },
            ],
            "inventory_targeting": {
                "deal_group_ids_to_include": [
                    "<value 1>",
                    "<value 2>",
                    "<value 3>",
                ],
                "deal_group_ids_to_exclude": [
                    "<value 1>",
                    "<value 2>",
                    "<value 3>",
                ],
                "deal_ids_to_exclude": [
                    117039,
                    278677,
                    217940,
                ],
                "deal_ids_to_include": None,
                "include_default_on_deals": True,
            },
            "is_non_decisioned": True,
            "flights": [
                {
                    "allocation_type": ttd_workflows.AllocationType.MAXIMUM,
                    "budget_in_advertiser_currency": 4070.96,
                    "budget_in_impressions": 901477,
                    "daily_target_in_advertiser_currency": 5847.35,
                    "daily_target_in_impressions": 257517,
                    "campaign_flight_id": 874887,
                },
            ],
            "caller_source": "<value>",
        },
        "validate_input_only": True,
    })

    assert res.ad_group_payload is not None

    # Handle response
    print(res.ad_group_payload)

```

### Override Server URL Per-Client

The default server can also be overridden globally by passing a URL to the `server_url: str` optional parameter when initializing the SDK client instance. For example:
```python
import os
import ttd_workflows
from ttd_workflows import Workflows


with Workflows(
    server_url="https://api.thetradedesk.com/workflows",
    ttd_auth=os.getenv("WORKFLOWS_TTD_AUTH"),
) as workflows:

    res = workflows.ad_groups.create(request={
        "primary_input": {
            "is_enabled": False,
            "description": "twine from gosh poor safely editor astride vice lost and",
            "budget": {
                "allocation_type": ttd_workflows.AllocationType.MAXIMUM,
                "budget_in_advertiser_currency": 3786.02,
                "budget_in_impressions": 783190,
                "daily_target_in_advertiser_currency": 9747.02,
                "daily_target_in_impressions": 985999,
            },
            "base_bid_cpm_in_advertiser_currency": 3785.04,
            "max_bid_cpm_in_advertiser_currency": 7447.3,
            "audience_targeting": {
                "audience_id": {
                    "value": "<value>",
                },
                "audience_accelerator_exclusions_enabled": True,
                "audience_booster_enabled": True,
                "audience_excluder_enabled": True,
                "audience_predictor_enabled": False,
                "cross_device_vendor_list_for_audience": [
                    107263,
                ],
                "recency_exclusion_window_in_minutes": 90062,
                "target_trackable_users_enabled": True,
                "use_mc_id_as_primary": True,
            },
            "roi_goal": {
                "maximize_reach": True,
                "maximize_ltv_incremental_reach": False,
                "cpc_in_advertiser_currency": 2280.31,
                "ctr_in_percent": None,
                "nielsen_otp_in_percent": 5175.21,
                "cpa_in_advertiser_currency": 2544.37,
                "return_on_ad_spend_percent": 8201.47,
                "vcr_in_percent": 4846.08,
                "viewability_in_percent": None,
                "vcpm_in_advertiser_currency": 4649.53,
                "cpcv_in_advertiser_currency": 313.95,
                "miaozhen_otp_in_percent": 4704.1,
                "new_buyer_target_value": 287261,
            },
            "associated_bid_lists": [
                {
                    "bid_list_id": "<id>",
                    "is_enabled": False,
                    "is_default_for_dimension": True,
                },
            ],
            "creative_ids": None,
            "custom_labels": [
                "<value 1>",
                "<value 2>",
            ],
            "owned_bid_lists": [
                {
                    "name": "<value>",
                    "adjustment_type": ttd_workflows.BidListAdjustmentType.INCLUSION,
                    "resolution_type": ttd_workflows.MultipleMatchResolutionType.APPLY_MINIMUM_ADJUSTMENT,
                    "dimensions": None,
                    "bid_lines": [
                        ttd_workflows.BidLineCreateInput(
                            ad_format_id="<id>",
                            domain_fragment="<value>",
                            universal_category_taxonomy_id="<id>",
                            browser=ttd_workflows.Browser.FIREFOX,
                            browser_id=ttd_workflows.BrowserInput.WEB_VIEW,
                            carrier_id="<id>",
                            device_model_id=619516,
                            device_type=ttd_workflows.DeviceType.HOME_ASSISTANT,
                            geo_segment_id="<id>",
                            hour_of_week=196853,
                            language_id=None,
                            os_name="<value>",
                            private_contract_id="<id>",
                            recency_window_in_minutes=ttd_workflows.Int32Range(
                                min=310003,
                                max=830650,
                            ),
                            rendering_context=ttd_workflows.RenderingContext.MOBILE_OPTIMIZED_WEB,
                            supply_vendor_id="<id>",
                            temperature_bucket_in_celsius=ttd_workflows.DecimalRange(
                                min=5300.13,
                                max=6724.65,
                            ),
                            ads_txt_seller_type=ttd_workflows.AdsTxtSellerType.UNAUTHORIZED,
                            video_muted_state=ttd_workflows.VideoMutedState.SOMETIMES_AUTO_MUTED,
                            video_playback_type=ttd_workflows.VideoPlaybackType.INTERSTITIAL_SLIDER_FLOATING,
                            video_player_size=ttd_workflows.VideoPlayerSize.UNKNOWN,
                            video_quality=ttd_workflows.VideoQuality.PROSUMER,
                            video_skippability=ttd_workflows.VideoSkippability.UNKNOWN,
                            factual_proximity_target=ttd_workflows.FactualProximityTargetInput(
                                targeting_code_id=805010,
                                design_id=285917,
                            ),
                            impression_placement_value=None,
                            video_truth_score_range=ttd_workflows.DecimalRange(
                                min=None,
                                max=6170.87,
                            ),
                            video_viewability_score_range=ttd_workflows.DecimalRange(
                                min=8523.19,
                                max=694.2,
                            ),
                            display_viewability_score_range=ttd_workflows.DecimalRange(
                                min=3048.15,
                                max=8769.98,
                            ),
                            peer39_language_id="<id>",
                            double_verify_bot_avoidance_category=ttd_workflows.DoubleVerifyBotAvoidance.FRAUD_NO_ADS,
                            contextual_app_category_id="<id>",
                            publisher_id="<id>",
                            integral_viewability_category_id="<id>",
                            integral_viewability_category=ttd_workflows.IntegralViewabilityInput.IN_VIEW70,
                            integral_video_viewability_category_id="<id>",
                            integral_video_viewability_category=ttd_workflows.IntegralVideoViewabilityInput.IN_VIEW60,
                            double_verify_viewability_category=ttd_workflows.DoubleVerifyDisplayViewability.TOP50,
                            double_verify_video_viewability_category=ttd_workflows.DoubleVerifyVideoViewability.VIEWABILITY60,
                            peer39_viewability_category_id="<id>",
                            peer39_viewability_category=ttd_workflows.Peer39ViewabilityInput.TOP80,
                            video_completion_rate_score_range=ttd_workflows.DecimalRange(
                                min=2081.25,
                                max=547.05,
                            ),
                            internet_connection_input=ttd_workflows.InternetConnectionTypeInput.CELLULAR_NETWORK4_G,
                            internet_connection_type_id=ttd_workflows.InternetConnectionTypeInput.UNKNOWN,
                            internet_connection=ttd_workflows.InternetConnectionType.CELLULAR_NETWORK_UNKNOWN,
                            rtb_asia_page_quality_category=ttd_workflows.RTBAsiaViewability.BLOCK_MODERATE_AND_HIGH_RISK,
                            rtb_asia_video_page_quality_category=ttd_workflows.RTBAsiaViewability.BLOCK_MODERATE_AND_HIGH_RISK,
                            supply_path_optimization_list_id=974702,
                            market_type=ttd_workflows.MarketTypeBidList.PMP_NOT_SPECIFIED,
                            weather_condition=ttd_workflows.WeatherCondition.WIND,
                            frequency_adjustment=ttd_workflows.FrequencyAdjustmentInput(
                                counter_id="<id>",
                                times_shown=ttd_workflows.Int32Range(
                                    min=800683,
                                    max=874268,
                                ),
                            ),
                            seller_domain="<value>",
                            digital_out_of_home_venue_type_id="<id>",
                            native_placement_type=ttd_workflows.NativePlacementType.IN_FEED,
                            native_context_type=ttd_workflows.NativeContextType.ARTICLE,
                            idiosyncratic_segment=ttd_workflows.IdiosyncraticSegment.LIGHT_TV_VIEWERS2,
                            tencent_page_quality_category=ttd_workflows.TencentPageQualityInput.BLOCK_HIGH_RISK,
                            domain_class_id=659746,
                            geofence_third_party_data_and_brand=ttd_workflows.GeofenceThirdPartyDataAndBrandInput(
                                data_id=434109,
                                brand_id=None,
                            ),
                            genre_id="<id>",
                            livestream=ttd_workflows.Livestream.NOT_LIVE,
                            production_quality=ttd_workflows.ProductionQuality.UNKNOWN,
                            production_quality_id=ttd_workflows.ProductionQualityInput.PROSUMER,
                            content_rating_id="<id>",
                            content_duration=ttd_workflows.ContentDuration.BETWEEN90_AND105_MINUTES,
                            quality_score_range=ttd_workflows.DecimalRange(
                                min=3537.75,
                                max=None,
                            ),
                            atmospheric_condition=ttd_workflows.AtmosphericCondition.LOW,
                            marketplace_id="<id>",
                            audience_reach_percentage_tier=ttd_workflows.AudienceReachPercentageTier.UNKNOWN,
                            content_transparency=ttd_workflows.ContentTransparency.NON_TRANSPARENT,
                            full_referrer_url=ttd_workflows.FullReferrerURL.UNKNOWN,
                            likely_refresh_rate=ttd_workflows.LikelyRefreshRate.UNDER15,
                            rewarded=ttd_workflows.Rewarded.IS_REWARDED,
                            feed_id=254437,
                            live_event_id="<id>",
                            live_event_type_id="<id>",
                            extended_zip_code_group_segment_third_party_data_id=484608,
                            content_language_id=None,
                            ad_to_content_ratio_range=ttd_workflows.DecimalRange(
                                min=4649.53,
                                max=313.95,
                            ),
                            ads_in_view_range=ttd_workflows.DecimalRange(
                                min=4704.1,
                                max=None,
                            ),
                            bid_adjustment=9049.5,
                            volume_control_priority=ttd_workflows.VolumeControlPriority.TWO,
                            max_bid=3435.49,
                        ),
                    ],
                    "source": ttd_workflows.BidListSource.USER,
                    "associate_behavior": ttd_workflows.BidListAssociateBehavior.ASSOCIATE_AND_ENABLE,
                    "dimension_config": {
                        "geo": {
                            "location_context_type": ttd_workflows.LocationContextTypeInput.REALTIME,
                        },
                    },
                    "is_default_for_dimension": False,
                },
            ],
            "name": "<value>",
            "channel": ttd_workflows.AdGroupChannel.DISPLAY,
            "funnel_location": ttd_workflows.AdGroupFunnelLocation.CONSIDERATION,
            "market_type": ttd_workflows.MarketTypeInput.PRIVATE_MARKET_ONLY,
            "programmatic_guaranteed_private_contract_id": "<id>",
            "include_defaults_from_campaign": False,
        },
        "campaign_id": "<id>",
        "advanced_input": {
            "koa_optimization_settings": {
                "are_future_koa_features_enabled": False,
                "predictive_clearing_enabled": False,
            },
            "comscore_settings": {
                "is_enabled": False,
                "population_id": None,
                "demographic_member_ids": [
                    959580,
                    236376,
                ],
                "mobile_demographic_member_ids": [
                    664689,
                    827980,
                    21321,
                ],
            },
            "contract_targeting": {
                "allow_open_market_bidding_when_targeting_contracts": True,
            },
            "dimensional_bidding_auto_optimization_settings": [
                [],
                [],
            ],
            "is_use_clicks_as_conversions_enabled": False,
            "is_use_secondary_conversions_enabled": False,
            "nielsen_tracking_attributes": {
                "enhanced_reporting_option": ttd_workflows.EnhancedNielsenReportingOptionsInput.SITE,
                "gender": ttd_workflows.TargetingGenderInput.MALE,
                "start_age": ttd_workflows.TargetingStartAgeInput.TWENTY_FIVE,
                "end_age": ttd_workflows.TargetingEndAgeInput.SEVENTEEN,
                "countries": [
                    "<value 1>",
                    "<value 2>",
                    "<value 3>",
                ],
            },
            "new_frequency_configs": [
                {
                    "counter_name": None,
                    "frequency_cap": 375286,
                    "frequency_goal": 534735,
                    "reset_interval_in_minutes": 788122,
                },
            ],
            "inventory_targeting": {
                "deal_group_ids_to_include": [
                    "<value 1>",
                    "<value 2>",
                    "<value 3>",
                ],
                "deal_group_ids_to_exclude": [
                    "<value 1>",
                    "<value 2>",
                    "<value 3>",
                ],
                "deal_ids_to_exclude": [
                    117039,
                    278677,
                    217940,
                ],
                "deal_ids_to_include": None,
                "include_default_on_deals": True,
            },
            "is_non_decisioned": True,
            "flights": [
                {
                    "allocation_type": ttd_workflows.AllocationType.MAXIMUM,
                    "budget_in_advertiser_currency": 4070.96,
                    "budget_in_impressions": 901477,
                    "daily_target_in_advertiser_currency": 5847.35,
                    "daily_target_in_impressions": 257517,
                    "campaign_flight_id": 874887,
                },
            ],
            "caller_source": "<value>",
        },
        "validate_input_only": True,
    })

    assert res.ad_group_payload is not None

    # Handle response
    print(res.ad_group_payload)

```
<!-- End Server Selection [server] -->

<!-- Start Custom HTTP Client [http-client] -->
## Custom HTTP Client

The Python SDK makes API calls using the [httpx](https://www.python-httpx.org/) HTTP library.  In order to provide a convenient way to configure timeouts, cookies, proxies, custom headers, and other low-level configuration, you can initialize the SDK client with your own HTTP client instance.
Depending on whether you are using the sync or async version of the SDK, you can pass an instance of `HttpClient` or `AsyncHttpClient` respectively, which are Protocol's ensuring that the client has the necessary methods to make API calls.
This allows you to wrap the client with your own custom logic, such as adding custom headers, logging, or error handling, or you can just pass an instance of `httpx.Client` or `httpx.AsyncClient` directly.

For example, you could specify a header for every request that this sdk makes as follows:
```python
from ttd_workflows import Workflows
import httpx

http_client = httpx.Client(headers={"x-custom-header": "someValue"})
s = Workflows(client=http_client)
```

or you could wrap the client with your own custom logic:
```python
from ttd_workflows import Workflows
from ttd_workflows.httpclient import AsyncHttpClient
import httpx

class CustomClient(AsyncHttpClient):
    client: AsyncHttpClient

    def __init__(self, client: AsyncHttpClient):
        self.client = client

    async def send(
        self,
        request: httpx.Request,
        *,
        stream: bool = False,
        auth: Union[
            httpx._types.AuthTypes, httpx._client.UseClientDefault, None
        ] = httpx.USE_CLIENT_DEFAULT,
        follow_redirects: Union[
            bool, httpx._client.UseClientDefault
        ] = httpx.USE_CLIENT_DEFAULT,
    ) -> httpx.Response:
        request.headers["Client-Level-Header"] = "added by client"

        return await self.client.send(
            request, stream=stream, auth=auth, follow_redirects=follow_redirects
        )

    def build_request(
        self,
        method: str,
        url: httpx._types.URLTypes,
        *,
        content: Optional[httpx._types.RequestContent] = None,
        data: Optional[httpx._types.RequestData] = None,
        files: Optional[httpx._types.RequestFiles] = None,
        json: Optional[Any] = None,
        params: Optional[httpx._types.QueryParamTypes] = None,
        headers: Optional[httpx._types.HeaderTypes] = None,
        cookies: Optional[httpx._types.CookieTypes] = None,
        timeout: Union[
            httpx._types.TimeoutTypes, httpx._client.UseClientDefault
        ] = httpx.USE_CLIENT_DEFAULT,
        extensions: Optional[httpx._types.RequestExtensions] = None,
    ) -> httpx.Request:
        return self.client.build_request(
            method,
            url,
            content=content,
            data=data,
            files=files,
            json=json,
            params=params,
            headers=headers,
            cookies=cookies,
            timeout=timeout,
            extensions=extensions,
        )

s = Workflows(async_client=CustomClient(httpx.AsyncClient()))
```
### httpx2 (Pydantic's httpx fork)

[httpx2](https://httpx2.pydantic.dev/) is Pydantic's maintained fork of `httpx`. To run this SDK on httpx2, call `alias_httpx()` at your program's entry point, before importing the SDK, so every `import httpx` — including the ones inside the SDK — resolves to `httpx2`:
```python
import httpx2

httpx2.alias_httpx()

from ttd_workflows import Workflows

s = Workflows()
```

An SDK can also be generated against httpx2 directly, so it depends on the fork instead of `httpx`, by setting `python.httpClientLibrary: httpx2` in `gen.yaml`.
<!-- End Custom HTTP Client [http-client] -->

<!-- Start Resource Management [resource-management] -->
## Resource Management

The `Workflows` class implements the context manager protocol and registers a finalizer function to close the underlying sync and async HTTPX clients it uses under the hood. This will close HTTP connections, release memory and free up other resources held by the SDK. In short-lived Python programs and notebooks that make a few SDK method calls, resource management may not be a concern. However, in longer-lived programs, it is beneficial to create a single SDK instance via a [context manager][context-manager] and reuse it across the application.

[context-manager]: https://docs.python.org/3/reference/datamodel.html#context-managers

```python
import os
from ttd_workflows import Workflows
def main():

    with Workflows(
        ttd_auth=os.getenv("WORKFLOWS_TTD_AUTH"),
    ) as workflows:
        # Rest of application here...
        pass


# Or when using async:
async def amain():

    async with Workflows(
        ttd_auth=os.getenv("WORKFLOWS_TTD_AUTH"),
    ) as workflows:
        # Rest of application here...
        pass
```
<!-- End Resource Management [resource-management] -->

<!-- Start Debugging [debug] -->
## Debugging

You can setup your SDK to emit debug logs for SDK requests and responses.

You can pass your own logger class directly into your SDK.
```python
from ttd_workflows import Workflows
import logging

logging.basicConfig(level=logging.DEBUG)
s = Workflows(debug_logger=logging.getLogger("ttd_workflows"))
```

You can also enable a default debug logger by setting an environment variable `WORKFLOWS_DEBUG` to `true`, `1`, `yes` or `on` (case-insensitive). Any other value leaves it off.
<!-- End Debugging [debug] -->

<!-- Placeholder for Future Speakeasy SDK Sections -->
