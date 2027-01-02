<!-- Start SDK Example Usage [usage] -->
```python
# Synchronous Example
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

</br>

The same SDK client can also be used to make asynchronous requests by importing asyncio.

```python
# Asynchronous Example
import asyncio
import os
import ttd_workflows
from ttd_workflows import Workflows

async def main():

    async with Workflows(
        ttd_auth=os.getenv("WORKFLOWS_TTD_AUTH"),
    ) as workflows:

        res = await workflows.ad_groups.create_async(request={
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

asyncio.run(main())
```
<!-- End SDK Example Usage [usage] -->