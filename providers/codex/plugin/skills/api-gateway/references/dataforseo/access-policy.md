# DataForSEO access policy

An access policy limits which endpoints DataForSEO connections may call through Maton. Change it only when the user asks; see the Connections section of SKILL.md. Also at https://docs.maton.ai/dataforseo#permissions.

## Read-only access policy

The rules the Maton console saves when the user picks **Read** for DataForSEO: its 324 read-only endpoints. Endpoints Maton has found to return credentials, start jobs, or spend credits are left out; a few reads that can change state or return a secret depending on their parameters stay in, and their descriptions say how. Save them as `policy.json` and pass `--access-policy-file policy.json` to `maton connection create` or `maton connection update`; trim or extend them when the user wants narrower or wider access.

```bash
maton connection create dataforseo --access-policy-file policy.json
maton connection update {connection_id} --access-policy-file policy.json
```

```json
{
  "allow": [
    {"method": "GET", "path": "v3/ai_optimization/ai_keyword_data/available_filters"},
    {"method": "GET", "path": "v3/ai_optimization/ai_keyword_data/locations_and_languages"},
    {"method": "GET", "path": "v3/ai_optimization/chat_gpt/llm_responses/models"},
    {"method": "GET", "path": "v3/ai_optimization/chat_gpt/llm_responses/task_get/{id}"},
    {"method": "GET", "path": "v3/ai_optimization/chat_gpt/llm_responses/tasks_ready"},
    {"method": "GET", "path": "v3/ai_optimization/chat_gpt/llm_scraper/languages"},
    {"method": "GET", "path": "v3/ai_optimization/chat_gpt/llm_scraper/locations"},
    {"method": "GET", "path": "v3/ai_optimization/chat_gpt/llm_scraper/locations/{id}"},
    {"method": "GET", "path": "v3/ai_optimization/chat_gpt/llm_scraper/task_get/advanced/{id}"},
    {"method": "GET", "path": "v3/ai_optimization/chat_gpt/llm_scraper/task_get/html/{id}"},
    {"method": "GET", "path": "v3/ai_optimization/chat_gpt/llm_scraper/tasks_ready"},
    {"method": "GET", "path": "v3/ai_optimization/claude/llm_responses/models"},
    {"method": "GET", "path": "v3/ai_optimization/claude/llm_responses/task_get/{id}"},
    {"method": "GET", "path": "v3/ai_optimization/claude/llm_responses/tasks_ready"},
    {"method": "GET", "path": "v3/ai_optimization/gemini/llm_responses/models"},
    {"method": "GET", "path": "v3/ai_optimization/gemini/llm_responses/task_get/{id}"},
    {"method": "GET", "path": "v3/ai_optimization/gemini/llm_responses/tasks_ready"},
    {"method": "GET", "path": "v3/ai_optimization/gemini/llm_scraper/languages"},
    {"method": "GET", "path": "v3/ai_optimization/gemini/llm_scraper/locations"},
    {"method": "GET", "path": "v3/ai_optimization/gemini/llm_scraper/task_get/advanced/{id}"},
    {"method": "GET", "path": "v3/ai_optimization/gemini/llm_scraper/task_get/html/{id}"},
    {"method": "GET", "path": "v3/ai_optimization/gemini/llm_scraper/tasks_ready"},
    {"method": "GET", "path": "v3/ai_optimization/llm_mentions/available_filters"},
    {"method": "GET", "path": "v3/ai_optimization/llm_mentions/locations_and_languages"},
    {"method": "GET", "path": "v3/ai_optimization/perplexity/llm_responses/models"},
    {"method": "POST", "path": "v3/app_data/errors"},
    {"method": "POST", "path": "v3/app_data/id_list"},
    {"method": "GET", "path": "v3/app_data/tasks_ready"},
    {"method": "GET", "path": "v3/app_data/apple/app_info/task_get/advanced/{id}"},
    {"method": "GET", "path": "v3/app_data/apple/app_info/tasks_ready"},
    {"method": "GET", "path": "v3/app_data/apple/app_list/task_get/advanced/{id}"},
    {"method": "GET", "path": "v3/app_data/apple/app_list/tasks_ready"},
    {"method": "GET", "path": "v3/app_data/apple/app_listings/categories"},
    {"method": "GET", "path": "v3/app_data/apple/app_reviews/task_get/advanced/{id}"},
    {"method": "GET", "path": "v3/app_data/apple/app_reviews/tasks_ready"},
    {"method": "GET", "path": "v3/app_data/apple/app_searches/task_get/advanced/{id}"},
    {"method": "GET", "path": "v3/app_data/apple/app_searches/tasks_ready"},
    {"method": "GET", "path": "v3/app_data/apple/categories"},
    {"method": "GET", "path": "v3/app_data/apple/languages"},
    {"method": "GET", "path": "v3/app_data/apple/locations"},
    {"method": "GET", "path": "v3/app_data/google/app_info/task_get/advanced/{id}"},
    {"method": "GET", "path": "v3/app_data/google/app_info/task_get/html/{id}"},
    {"method": "GET", "path": "v3/app_data/google/app_info/tasks_ready"},
    {"method": "GET", "path": "v3/app_data/google/app_list/task_get/advanced/{id}"},
    {"method": "GET", "path": "v3/app_data/google/app_list/task_get/html/{id}"},
    {"method": "GET", "path": "v3/app_data/google/app_list/tasks_ready"},
    {"method": "GET", "path": "v3/app_data/google/app_listings/categories"},
    {"method": "GET", "path": "v3/app_data/google/app_reviews/task_get/advanced/{id}"},
    {"method": "GET", "path": "v3/app_data/google/app_reviews/task_get/html/{id}"},
    {"method": "GET", "path": "v3/app_data/google/app_reviews/tasks_ready"},
    {"method": "GET", "path": "v3/app_data/google/app_searches/task_get/advanced/{id}"},
    {"method": "GET", "path": "v3/app_data/google/app_searches/task_get/html/{id}"},
    {"method": "GET", "path": "v3/app_data/google/app_searches/tasks_ready"},
    {"method": "GET", "path": "v3/app_data/google/categories"},
    {"method": "GET", "path": "v3/app_data/google/languages"},
    {"method": "GET", "path": "v3/app_data/google/locations"},
    {"method": "GET", "path": "v3/app_data/google/locations/{id}"},
    {"method": "GET", "path": "v3/appendix/errors"},
    {"method": "GET", "path": "v3/appendix/status"},
    {"method": "GET", "path": "v3/appendix/user_data"},
    {"method": "GET", "path": "v3/backlinks/available_filters"},
    {"method": "POST", "path": "v3/backlinks/errors"},
    {"method": "POST", "path": "v3/backlinks/id_list"},
    {"method": "GET", "path": "v3/backlinks/index"},
    {"method": "POST", "path": "v3/business_data/errors"},
    {"method": "POST", "path": "v3/business_data/id_list"},
    {"method": "GET", "path": "v3/business_data/tasks_ready"},
    {"method": "GET", "path": "v3/business_data/business_listings/available_filters"},
    {"method": "GET", "path": "v3/business_data/business_listings/categories"},
    {"method": "GET", "path": "v3/business_data/business_listings/locations"},
    {"method": "GET", "path": "v3/business_data/google/extended_reviews/task_get/{id}"},
    {"method": "GET", "path": "v3/business_data/google/extended_reviews/tasks_ready"},
    {"method": "GET", "path": "v3/business_data/google/hotel_info/task_get/advanced/{id}"},
    {"method": "GET", "path": "v3/business_data/google/hotel_info/task_get/html/{id}"},
    {"method": "GET", "path": "v3/business_data/google/hotel_info/tasks_ready"},
    {"method": "GET", "path": "v3/business_data/google/hotel_searches/task_get/{id}"},
    {"method": "GET", "path": "v3/business_data/google/hotel_searches/tasks_ready"},
    {"method": "GET", "path": "v3/business_data/google/languages"},
    {"method": "GET", "path": "v3/business_data/google/locations"},
    {"method": "GET", "path": "v3/business_data/google/locations/{id}"},
    {"method": "GET", "path": "v3/business_data/google/my_business_info/task_get/{id}"},
    {"method": "GET", "path": "v3/business_data/google/my_business_info/tasks_ready"},
    {"method": "GET", "path": "v3/business_data/google/my_business_updates/task_get/{id}"},
    {"method": "GET", "path": "v3/business_data/google/my_business_updates/tasks_ready"},
    {"method": "GET", "path": "v3/business_data/google/questions_and_answers/task_get/{id}"},
    {"method": "GET", "path": "v3/business_data/google/questions_and_answers/tasks_ready"},
    {"method": "GET", "path": "v3/business_data/google/reviews/task_get/{id}"},
    {"method": "GET", "path": "v3/business_data/google/reviews/tasks_ready"},
    {"method": "GET", "path": "v3/business_data/tripadvisor/languages"},
    {"method": "GET", "path": "v3/business_data/tripadvisor/locations"},
    {"method": "GET", "path": "v3/business_data/tripadvisor/locations/{id}"},
    {"method": "GET", "path": "v3/business_data/tripadvisor/reviews/task_get/{id}"},
    {"method": "GET", "path": "v3/business_data/tripadvisor/reviews/tasks_ready"},
    {"method": "GET", "path": "v3/business_data/tripadvisor/search/task_get/{id}"},
    {"method": "GET", "path": "v3/business_data/tripadvisor/search/tasks_ready"},
    {"method": "GET", "path": "v3/business_data/trustpilot/reviews/task_get/{id}"},
    {"method": "GET", "path": "v3/business_data/trustpilot/reviews/tasks_ready"},
    {"method": "GET", "path": "v3/business_data/trustpilot/search/task_get/{id}"},
    {"method": "GET", "path": "v3/business_data/trustpilot/search/tasks_ready"},
    {"method": "GET", "path": "v3/content_analysis/available_filters"},
    {"method": "GET", "path": "v3/content_analysis/categories"},
    {"method": "POST", "path": "v3/content_analysis/id_list"},
    {"method": "GET", "path": "v3/content_analysis/languages"},
    {"method": "GET", "path": "v3/content_analysis/locations"},
    {"method": "POST", "path": "v3/domain_analytics/errors"},
    {"method": "POST", "path": "v3/domain_analytics/id_list"},
    {"method": "GET", "path": "v3/domain_analytics/technologies/available_filters"},
    {"method": "GET", "path": "v3/domain_analytics/technologies/languages"},
    {"method": "GET", "path": "v3/domain_analytics/technologies/locations"},
    {"method": "GET", "path": "v3/domain_analytics/technologies/technologies"},
    {"method": "GET", "path": "v3/domain_analytics/whois/available_filters"},
    {"method": "POST", "path": "v3/keywords_data/errors"},
    {"method": "POST", "path": "v3/keywords_data/id_list"},
    {"method": "GET", "path": "v3/keywords_data/bing/audience_estimation/industries"},
    {"method": "GET", "path": "v3/keywords_data/bing/audience_estimation/job_functions"},
    {"method": "GET", "path": "v3/keywords_data/bing/audience_estimation/task_get/{id}"},
    {"method": "GET", "path": "v3/keywords_data/bing/audience_estimation/tasks_ready"},
    {"method": "GET", "path": "v3/keywords_data/bing/keyword_performance/locations_and_languages"},
    {"method": "GET", "path": "v3/keywords_data/bing/keyword_performance/task_get/{id}"},
    {"method": "GET", "path": "v3/keywords_data/bing/keyword_performance/tasks_ready"},
    {"method": "GET", "path": "v3/keywords_data/bing/keywords_for_keywords/task_get/{id}"},
    {"method": "GET", "path": "v3/keywords_data/bing/keywords_for_keywords/tasks_ready"},
    {"method": "GET", "path": "v3/keywords_data/bing/keywords_for_site/task_get/{id}"},
    {"method": "GET", "path": "v3/keywords_data/bing/keywords_for_site/tasks_ready"},
    {"method": "GET", "path": "v3/keywords_data/bing/languages"},
    {"method": "GET", "path": "v3/keywords_data/bing/locations"},
    {"method": "GET", "path": "v3/keywords_data/bing/search_volume/task_get/{id}"},
    {"method": "GET", "path": "v3/keywords_data/bing/search_volume/tasks_ready"},
    {"method": "GET", "path": "v3/keywords_data/bing/search_volume_history/locations_and_languages"},
    {"method": "GET", "path": "v3/keywords_data/bing/search_volume_history/task_get/{id}"},
    {"method": "GET", "path": "v3/keywords_data/bing/search_volume_history/tasks_ready"},
    {"method": "GET", "path": "v3/keywords_data/clickstream_data/locations_and_languages"},
    {"method": "GET", "path": "v3/keywords_data/dataforseo_trends/locations"},
    {"method": "GET", "path": "v3/keywords_data/dataforseo_trends/locations/{id}"},
    {"method": "GET", "path": "v3/keywords_data/google_ads/ad_traffic_by_keywords/task_get/{id}"},
    {"method": "GET", "path": "v3/keywords_data/google_ads/ad_traffic_by_keywords/tasks_ready"},
    {"method": "GET", "path": "v3/keywords_data/google_ads/keywords_for_keywords/task_get/{id}"},
    {"method": "GET", "path": "v3/keywords_data/google_ads/keywords_for_keywords/tasks_ready"},
    {"method": "GET", "path": "v3/keywords_data/google_ads/keywords_for_site/task_get/{id}"},
    {"method": "GET", "path": "v3/keywords_data/google_ads/keywords_for_site/tasks_ready"},
    {"method": "GET", "path": "v3/keywords_data/google_ads/languages"},
    {"method": "GET", "path": "v3/keywords_data/google_ads/locations"},
    {"method": "GET", "path": "v3/keywords_data/google_ads/locations/{id}"},
    {"method": "GET", "path": "v3/keywords_data/google_ads/search_volume/task_get/{id}"},
    {"method": "GET", "path": "v3/keywords_data/google_ads/search_volume/tasks_ready"},
    {"method": "GET", "path": "v3/keywords_data/google_ads/status"},
    {"method": "GET", "path": "v3/keywords_data/google_trends/categories"},
    {"method": "GET", "path": "v3/keywords_data/google_trends/explore/task_get/{id}"},
    {"method": "GET", "path": "v3/keywords_data/google_trends/explore/tasks_ready"},
    {"method": "GET", "path": "v3/keywords_data/google_trends/languages"},
    {"method": "GET", "path": "v3/keywords_data/google_trends/locations"},
    {"method": "GET", "path": "v3/keywords_data/google_trends/locations/{id}"},
    {"method": "GET", "path": "v3/dataforseo_labs/available_filters"},
    {"method": "GET", "path": "v3/dataforseo_labs/categories"},
    {"method": "POST", "path": "v3/dataforseo_labs/errors"},
    {"method": "POST", "path": "v3/dataforseo_labs/id_list"},
    {"method": "GET", "path": "v3/dataforseo_labs/locations_and_languages"},
    {"method": "GET", "path": "v3/dataforseo_labs/status"},
    {"method": "GET", "path": "v3/dataforseo_labs/google/available_history"},
    {"method": "GET", "path": "v3/dataforseo_labs/google/categories_for_keywords/languages"},
    {"method": "POST", "path": "v3/merchant/errors"},
    {"method": "POST", "path": "v3/merchant/id_list"},
    {"method": "GET", "path": "v3/merchant/tasks_ready"},
    {"method": "GET", "path": "v3/merchant/amazon/asin/task_get/advanced/{id}"},
    {"method": "GET", "path": "v3/merchant/amazon/asin/task_get/html/{id}"},
    {"method": "GET", "path": "v3/merchant/amazon/asin/tasks_ready"},
    {"method": "GET", "path": "v3/merchant/amazon/languages"},
    {"method": "GET", "path": "v3/merchant/amazon/locations"},
    {"method": "GET", "path": "v3/merchant/amazon/locations/{id}"},
    {"method": "GET", "path": "v3/merchant/amazon/products/task_get/advanced/{id}"},
    {"method": "GET", "path": "v3/merchant/amazon/products/task_get/html/{id}"},
    {"method": "GET", "path": "v3/merchant/amazon/products/tasks_ready"},
    {"method": "GET", "path": "v3/merchant/amazon/sellers/task_get/advanced/{id}"},
    {"method": "GET", "path": "v3/merchant/amazon/sellers/task_get/html/{id}"},
    {"method": "GET", "path": "v3/merchant/amazon/sellers/tasks_ready"},
    {"method": "GET", "path": "v3/merchant/google/languages"},
    {"method": "GET", "path": "v3/merchant/google/locations"},
    {"method": "GET", "path": "v3/merchant/google/locations/{id}"},
    {"method": "GET", "path": "v3/merchant/google/product_info/task_get/advanced/{id}"},
    {"method": "GET", "path": "v3/merchant/google/product_info/tasks_ready"},
    {"method": "GET", "path": "v3/merchant/google/products/task_get/advanced/{id}"},
    {"method": "GET", "path": "v3/merchant/google/products/task_get/html/{id}"},
    {"method": "GET", "path": "v3/merchant/google/products/tasks_ready"},
    {"method": "GET", "path": "v3/merchant/google/sellers/task_get/advanced/{id}"},
    {"method": "GET", "path": "v3/merchant/google/sellers/tasks_ready"},
    {"method": "GET", "path": "v3/on_page/available_filters"},
    {"method": "POST", "path": "v3/on_page/content_parsing"},
    {"method": "POST", "path": "v3/on_page/duplicate_content"},
    {"method": "POST", "path": "v3/on_page/duplicate_tags"},
    {"method": "POST", "path": "v3/on_page/errors"},
    {"method": "POST", "path": "v3/on_page/id_list"},
    {"method": "POST", "path": "v3/on_page/keyword_density"},
    {"method": "GET", "path": "v3/on_page/lighthouse/audits"},
    {"method": "GET", "path": "v3/on_page/lighthouse/languages"},
    {"method": "GET", "path": "v3/on_page/lighthouse/task_get/json/{id}"},
    {"method": "GET", "path": "v3/on_page/lighthouse/tasks_ready"},
    {"method": "GET", "path": "v3/on_page/lighthouse/versions"},
    {"method": "POST", "path": "v3/on_page/links"},
    {"method": "POST", "path": "v3/on_page/microdata"},
    {"method": "POST", "path": "v3/on_page/non_indexable"},
    {"method": "POST", "path": "v3/on_page/pages"},
    {"method": "POST", "path": "v3/on_page/pages_by_resource"},
    {"method": "POST", "path": "v3/on_page/raw_html"},
    {"method": "POST", "path": "v3/on_page/redirect_chains"},
    {"method": "POST", "path": "v3/on_page/resources"},
    {"method": "GET", "path": "v3/on_page/summary/{id}"},
    {"method": "GET", "path": "v3/on_page/tasks_ready"},
    {"method": "POST", "path": "v3/on_page/uncrawlable_resources"},
    {"method": "POST", "path": "v3/on_page/waterfall"},
    {"method": "POST", "path": "v3/serp/errors"},
    {"method": "POST", "path": "v3/serp/id_list"},
    {"method": "GET", "path": "v3/serp/tasks_ready"},
    {"method": "GET", "path": "v3/serp/baidu/languages"},
    {"method": "GET", "path": "v3/serp/baidu/locations"},
    {"method": "GET", "path": "v3/serp/baidu/locations/{id}"},
    {"method": "GET", "path": "v3/serp/baidu/organic/task_get/advanced/{id}"},
    {"method": "GET", "path": "v3/serp/baidu/organic/task_get/html/{id}"},
    {"method": "GET", "path": "v3/serp/baidu/organic/task_get/regular/{id}"},
    {"method": "GET", "path": "v3/serp/baidu/organic/tasks_fixed"},
    {"method": "GET", "path": "v3/serp/baidu/organic/tasks_ready"},
    {"method": "GET", "path": "v3/serp/bing/languages"},
    {"method": "GET", "path": "v3/serp/bing/locations"},
    {"method": "GET", "path": "v3/serp/bing/locations/{id}"},
    {"method": "GET", "path": "v3/serp/bing/organic/task_get/advanced/{id}"},
    {"method": "GET", "path": "v3/serp/bing/organic/task_get/html/{id}"},
    {"method": "GET", "path": "v3/serp/bing/organic/task_get/regular/{id}"},
    {"method": "GET", "path": "v3/serp/bing/organic/tasks_fixed"},
    {"method": "GET", "path": "v3/serp/bing/organic/tasks_ready"},
    {"method": "GET", "path": "v3/serp/google/ads_advertisers/locations"},
    {"method": "GET", "path": "v3/serp/google/ads_advertisers/task_get/advanced/{id}"},
    {"method": "GET", "path": "v3/serp/google/ads_advertisers/tasks_ready"},
    {"method": "GET", "path": "v3/serp/google/ads_search/locations"},
    {"method": "GET", "path": "v3/serp/google/ads_search/task_get/advanced/{id}"},
    {"method": "GET", "path": "v3/serp/google/ads_search/tasks_ready"},
    {"method": "GET", "path": "v3/serp/google/ai_mode/languages"},
    {"method": "GET", "path": "v3/serp/google/ai_mode/task_get/advanced/{id}"},
    {"method": "GET", "path": "v3/serp/google/ai_mode/task_get/html/{id}"},
    {"method": "GET", "path": "v3/serp/google/ai_mode/tasks_fixed"},
    {"method": "GET", "path": "v3/serp/google/ai_mode/tasks_ready"},
    {"method": "GET", "path": "v3/serp/google/autocomplete/task_get/advanced/{id}"},
    {"method": "GET", "path": "v3/serp/google/autocomplete/tasks_fixed"},
    {"method": "GET", "path": "v3/serp/google/autocomplete/tasks_ready"},
    {"method": "GET", "path": "v3/serp/google/dataset_info/task_get/advanced/{id}"},
    {"method": "GET", "path": "v3/serp/google/dataset_info/tasks_fixed"},
    {"method": "GET", "path": "v3/serp/google/dataset_info/tasks_ready"},
    {"method": "GET", "path": "v3/serp/google/dataset_search/task_get/advanced/{id}"},
    {"method": "GET", "path": "v3/serp/google/dataset_search/tasks_fixed"},
    {"method": "GET", "path": "v3/serp/google/dataset_search/tasks_ready"},
    {"method": "GET", "path": "v3/serp/google/finance_explore/task_get/advanced/{id}"},
    {"method": "GET", "path": "v3/serp/google/finance_explore/task_get/html/{id}"},
    {"method": "GET", "path": "v3/serp/google/finance_explore/tasks_ready"},
    {"method": "GET", "path": "v3/serp/google/finance_markets/task_get/advanced/{id}"},
    {"method": "GET", "path": "v3/serp/google/finance_markets/task_get/html/{id}"},
    {"method": "GET", "path": "v3/serp/google/finance_markets/tasks_ready"},
    {"method": "GET", "path": "v3/serp/google/finance_quote/task_get/advanced/{id}"},
    {"method": "GET", "path": "v3/serp/google/finance_quote/task_get/html/{id}"},
    {"method": "GET", "path": "v3/serp/google/finance_quote/tasks_ready"},
    {"method": "GET", "path": "v3/serp/google/finance_ticker_search/task_get/advanced/{id}"},
    {"method": "GET", "path": "v3/serp/google/finance_ticker_search/tasks_ready"},
    {"method": "GET", "path": "v3/serp/google/images/task_get/advanced/{id}"},
    {"method": "GET", "path": "v3/serp/google/images/task_get/html/{id}"},
    {"method": "GET", "path": "v3/serp/google/images/tasks_fixed"},
    {"method": "GET", "path": "v3/serp/google/images/tasks_ready"},
    {"method": "GET", "path": "v3/serp/google/jobs/task_get/advanced/{id}"},
    {"method": "GET", "path": "v3/serp/google/jobs/task_get/html/{id}"},
    {"method": "GET", "path": "v3/serp/google/jobs/tasks_fixed"},
    {"method": "GET", "path": "v3/serp/google/jobs/tasks_ready"},
    {"method": "GET", "path": "v3/serp/google/languages"},
    {"method": "GET", "path": "v3/serp/google/local_finder/task_get/advanced/{id}"},
    {"method": "GET", "path": "v3/serp/google/local_finder/task_get/html/{id}"},
    {"method": "GET", "path": "v3/serp/google/local_finder/tasks_fixed"},
    {"method": "GET", "path": "v3/serp/google/local_finder/tasks_ready"},
    {"method": "GET", "path": "v3/serp/google/locations"},
    {"method": "GET", "path": "v3/serp/google/locations/{id}"},
    {"method": "GET", "path": "v3/serp/google/maps/task_get/advanced/{id}"},
    {"method": "GET", "path": "v3/serp/google/maps/tasks_fixed"},
    {"method": "GET", "path": "v3/serp/google/maps/tasks_ready"},
    {"method": "GET", "path": "v3/serp/google/news/task_get/advanced/{id}"},
    {"method": "GET", "path": "v3/serp/google/news/task_get/html/{id}"},
    {"method": "GET", "path": "v3/serp/google/news/tasks_fixed"},
    {"method": "GET", "path": "v3/serp/google/news/tasks_ready"},
    {"method": "GET", "path": "v3/serp/google/organic/task_get/advanced/{id}"},
    {"method": "GET", "path": "v3/serp/google/organic/task_get/html/{id}"},
    {"method": "GET", "path": "v3/serp/google/organic/task_get/regular/{id}"},
    {"method": "GET", "path": "v3/serp/google/organic/tasks_fixed"},
    {"method": "GET", "path": "v3/serp/google/organic/tasks_ready"},
    {"method": "GET", "path": "v3/serp/google/search_by_image/task_get/advanced/{id}"},
    {"method": "GET", "path": "v3/serp/google/search_by_image/tasks_fixed"},
    {"method": "GET", "path": "v3/serp/google/search_by_image/tasks_ready"},
    {"method": "GET", "path": "v3/serp/naver/organic/task_get/advanced/{id}"},
    {"method": "GET", "path": "v3/serp/naver/organic/task_get/html/{id}"},
    {"method": "GET", "path": "v3/serp/naver/organic/task_get/regular/{id}"},
    {"method": "GET", "path": "v3/serp/naver/organic/tasks_fixed"},
    {"method": "GET", "path": "v3/serp/naver/organic/tasks_ready"},
    {"method": "GET", "path": "v3/serp/seznam/languages"},
    {"method": "GET", "path": "v3/serp/seznam/locations"},
    {"method": "GET", "path": "v3/serp/seznam/locations/{id}"},
    {"method": "GET", "path": "v3/serp/seznam/organic/task_get/advanced/{id}"},
    {"method": "GET", "path": "v3/serp/seznam/organic/task_get/html/{id}"},
    {"method": "GET", "path": "v3/serp/seznam/organic/task_get/regular/{id}"},
    {"method": "GET", "path": "v3/serp/seznam/organic/tasks_fixed"},
    {"method": "GET", "path": "v3/serp/seznam/organic/tasks_ready"},
    {"method": "GET", "path": "v3/serp/yahoo/languages"},
    {"method": "GET", "path": "v3/serp/yahoo/locations"},
    {"method": "GET", "path": "v3/serp/yahoo/locations/{id}"},
    {"method": "GET", "path": "v3/serp/yahoo/organic/task_get/advanced/{id}"},
    {"method": "GET", "path": "v3/serp/yahoo/organic/task_get/html/{id}"},
    {"method": "GET", "path": "v3/serp/yahoo/organic/task_get/regular/{id}"},
    {"method": "GET", "path": "v3/serp/yahoo/organic/tasks_fixed"},
    {"method": "GET", "path": "v3/serp/yahoo/organic/tasks_ready"},
    {"method": "GET", "path": "v3/serp/youtube/languages"},
    {"method": "GET", "path": "v3/serp/youtube/locations"},
    {"method": "GET", "path": "v3/serp/youtube/locations/{id}"},
    {"method": "GET", "path": "v3/serp/youtube/organic/task_get/advanced/{id}"},
    {"method": "GET", "path": "v3/serp/youtube/organic/tasks_ready"},
    {"method": "GET", "path": "v3/serp/youtube/video_comments/task_get/advanced/{id}"},
    {"method": "GET", "path": "v3/serp/youtube/video_comments/tasks_fixed"},
    {"method": "GET", "path": "v3/serp/youtube/video_comments/tasks_ready"},
    {"method": "GET", "path": "v3/serp/youtube/video_info/task_get/advanced/{id}"},
    {"method": "GET", "path": "v3/serp/youtube/video_info/tasks_fixed"},
    {"method": "GET", "path": "v3/serp/youtube/video_info/tasks_ready"},
    {"method": "GET", "path": "v3/serp/youtube/video_subtitles/task_get/advanced/{id}"},
    {"method": "GET", "path": "v3/serp/youtube/video_subtitles/tasks_fixed"},
    {"method": "GET", "path": "v3/serp/youtube/video_subtitles/tasks_ready"}
  ],
  "deny": []
}
```

## Endpoints

The DataForSEO endpoints Maton has reviewed, each marked read or write, for building custom rules. Paths are relative to the app, as in an access policy; `{id}` matches one path segment.

| Method | Path | Access | Resource | Description |
| --- | --- | --- | --- | --- |
| GET | v3/ai_optimization/ai_keyword_data/available_filters | read | ai optimization ai keyword data | List the filters AI Optimization AI keyword data endpoints accept. |
| POST | v3/ai_optimization/ai_keyword_data/keywords_search_volume/live | write | ai optimization ai keyword data | This endpoint provides search volume data for your target keywords, reflecting their estimated usage in AI tools. Billed per request. |
| GET | v3/ai_optimization/ai_keyword_data/locations_and_languages | read | ai optimization ai keyword data | List the locations and languages AI Optimization AI keyword data supports. |
| POST | v3/ai_optimization/chat_gpt/llm_responses/live | write | ai optimization chatgpt | Live ChatGPT LLM Responses endpoint allows you to retrieve structured responses from a specific ChatGPT AI model, based on the input parameters. Billed per request. |
| GET | v3/ai_optimization/chat_gpt/llm_responses/models | read | ai optimization chatgpt | You will receive the list of available Chat GPT AI models by calling this API. |
| GET | v3/ai_optimization/chat_gpt/llm_responses/task_get/{id} | read | ai optimization chatgpt | Get the results of an AI Optimization ChatGPT LLM responses task. |
| POST | v3/ai_optimization/chat_gpt/llm_responses/task_post | write | ai optimization chatgpt | Create AI Optimization ChatGPT LLM responses tasks. Billed per task. |
| GET | v3/ai_optimization/chat_gpt/llm_responses/tasks_ready | read | ai optimization chatgpt | List completed AI Optimization ChatGPT LLM responses tasks whose results are ready. |
| GET | v3/ai_optimization/chat_gpt/llm_scraper/languages | read | ai optimization chatgpt | List the languages AI Optimization ChatGPT llm scraper supports. |
| POST | v3/ai_optimization/chat_gpt/llm_scraper/live/advanced | write | ai optimization chatgpt | Live ChatGPT LLM Scraper endpoint provides results from ChatGPT searches. Billed per request. |
| POST | v3/ai_optimization/chat_gpt/llm_scraper/live/html | write | ai optimization chatgpt | Live ChatGPT LLM Scraper API HTML provides a raw HTML page of the results for the specified keyword, language, and location. Billed per request. |
| GET | v3/ai_optimization/chat_gpt/llm_scraper/locations | read | ai optimization chatgpt | List the locations AI Optimization ChatGPT llm scraper supports. |
| GET | v3/ai_optimization/chat_gpt/llm_scraper/locations/{id} | read | ai optimization chatgpt | List the locations AI Optimization ChatGPT llm scraper supports. |
| GET | v3/ai_optimization/chat_gpt/llm_scraper/task_get/advanced/{id} | read | ai optimization chatgpt | Get the results of an AI Optimization ChatGPT llm scraper task (advanced). |
| GET | v3/ai_optimization/chat_gpt/llm_scraper/task_get/html/{id} | read | ai optimization chatgpt | Get the results of an AI Optimization ChatGPT llm scraper task (html). |
| POST | v3/ai_optimization/chat_gpt/llm_scraper/task_post | write | ai optimization chatgpt | Create AI Optimization ChatGPT llm scraper tasks. Billed per task. |
| GET | v3/ai_optimization/chat_gpt/llm_scraper/tasks_ready | read | ai optimization chatgpt | List completed AI Optimization ChatGPT llm scraper tasks whose results are ready. |
| POST | v3/ai_optimization/claude/llm_responses/live | write | ai optimization claude | Live Claude LLM Responses endpoint allows you to retrieve structured responses from a specific Claude model, based on the input parameters. Billed per request. |
| GET | v3/ai_optimization/claude/llm_responses/models | read | ai optimization claude | You will receive the list of available Claude AI models by calling this API. |
| GET | v3/ai_optimization/claude/llm_responses/task_get/{id} | read | ai optimization claude | Get the results of an AI Optimization Claude LLM responses task. |
| POST | v3/ai_optimization/claude/llm_responses/task_post | write | ai optimization claude | Create AI Optimization Claude LLM responses tasks. Billed per task. |
| GET | v3/ai_optimization/claude/llm_responses/tasks_ready | read | ai optimization claude | List completed AI Optimization Claude LLM responses tasks whose results are ready. |
| POST | v3/ai_optimization/gemini/llm_responses/live | write | ai optimization gemini | Live Gemini LLM Responses endpoint allows you to retrieve structured responses from a specific Gemini AI model, based on the input parameters. Billed per request. |
| GET | v3/ai_optimization/gemini/llm_responses/models | read | ai optimization gemini | You will receive the list of available Gemini AI models by calling this API. |
| GET | v3/ai_optimization/gemini/llm_responses/task_get/{id} | read | ai optimization gemini | Get the results of an AI Optimization Gemini LLM responses task. |
| POST | v3/ai_optimization/gemini/llm_responses/task_post | write | ai optimization gemini | Create AI Optimization Gemini LLM responses tasks. Billed per task. |
| GET | v3/ai_optimization/gemini/llm_responses/tasks_ready | read | ai optimization gemini | List completed AI Optimization Gemini LLM responses tasks whose results are ready. |
| GET | v3/ai_optimization/gemini/llm_scraper/languages | read | ai optimization gemini | List the languages AI Optimization Gemini llm scraper supports. |
| POST | v3/ai_optimization/gemini/llm_scraper/live/advanced | write | ai optimization gemini | Live Gemini LLM Scraper endpoint provides structured results from Gemini. Billed per request. |
| POST | v3/ai_optimization/gemini/llm_scraper/live/html | write | ai optimization gemini | Live Gemini LLM Scraper API HTML provides a raw HTML page of the results for the specified keyword, language (see the List of Languages), and location (see the List of Locations). Billed per request. |
| GET | v3/ai_optimization/gemini/llm_scraper/locations | read | ai optimization gemini | List the locations AI Optimization Gemini llm scraper supports. |
| GET | v3/ai_optimization/gemini/llm_scraper/task_get/advanced/{id} | read | ai optimization gemini | Get the results of an AI Optimization Gemini llm scraper task (advanced). |
| GET | v3/ai_optimization/gemini/llm_scraper/task_get/html/{id} | read | ai optimization gemini | Get the results of an AI Optimization Gemini llm scraper task (html). |
| POST | v3/ai_optimization/gemini/llm_scraper/task_post | write | ai optimization gemini | Create AI Optimization Gemini llm scraper tasks. Billed per task. |
| GET | v3/ai_optimization/gemini/llm_scraper/tasks_ready | read | ai optimization gemini | List completed AI Optimization Gemini llm scraper tasks whose results are ready. |
| GET | v3/ai_optimization/llm_mentions/available_filters | read | ai optimization llm mentions | List the filters AI Optimization LLM mentions endpoints accept. |
| POST | v3/ai_optimization/llm_mentions/historical/live | write | ai optimization llm mentions | Live LLM Mentions Historical endpoint provides month-by-month historical metrics for mentions of the keywords or domains specified in the target array of the request. Billed per request. |
| GET | v3/ai_optimization/llm_mentions/locations_and_languages | read | ai optimization llm mentions | List the locations and languages AI Optimization LLM mentions supports. |
| POST | v3/ai_optimization/llm_mentions/multi_target_metrics/live | write | ai optimization llm mentions | Live LLM Mentions Multi-Target Metrics endpoint provides aggregated metrics grouped by custom keys for mentions of the keywords or domains specified in the target array of the request. Billed per request. |
| POST | v3/ai_optimization/llm_mentions/search_mentions/live | write | ai optimization llm mentions | Live LLM Mentions Search endpoint provides mention data and related metrics from AI searches. Billed per request. |
| POST | v3/ai_optimization/llm_mentions/target_metrics/live | write | ai optimization llm mentions | Live LLM Mentions Target Metrics endpoint provides aggregated metrics for mentions of the keywords or domains specified in the target array of the request. Billed per request. |
| POST | v3/ai_optimization/llm_mentions/target_metrics_lite/live | write | ai optimization llm mentions | Get AI Optimization LLM mentions target metrics lite results in real time. Billed per request. |
| POST | v3/ai_optimization/llm_mentions/timeseries_delta/live | write | ai optimization llm mentions | The Live LLM Mentions Timeseries Delta endpoint provides the difference in historical mentions and AI search volume data between two specified dates. Billed per request. |
| POST | v3/ai_optimization/llm_mentions/timeseries_new_lost/live | write | ai optimization llm mentions | This endpoint will provide you with the number of new and lost LLM mentions, as well as ai_search_volume for the domain or keyword specified in the target field. Billed per request. |
| POST | v3/ai_optimization/llm_mentions/top_mentioned_brand_categories/live | write | ai optimization llm mentions | Live LLM Mentions Top Mentioned Brand Categories endpoint provides aggregated LLM mentions metrics grouped by the most frequently mentioned brand categories for the specified target. Billed per request. |
| POST | v3/ai_optimization/llm_mentions/top_mentioned_brand_categories_lite/live | write | ai optimization llm mentions | Get AI Optimization LLM mentions top mentioned brand categories lite results in real time. Billed per request. |
| POST | v3/ai_optimization/llm_mentions/top_mentioned_brands/live | write | ai optimization llm mentions | Live LLM Mentions Top Mentioned Brands endpoint provides aggregated LLM mentions metrics grouped by the most frequently mentioned brands for the specified target. Billed per request. |
| POST | v3/ai_optimization/llm_mentions/top_mentioned_brands_lite/live | write | ai optimization llm mentions | Get AI Optimization LLM mentions top mentioned brands lite results in real time. Billed per request. |
| POST | v3/ai_optimization/llm_mentions/top_mentioned_domains/live | write | ai optimization llm mentions | Live LLM Mentions Top Mentioned Domains endpoint provides aggregated LLM mentions metrics grouped by the most frequently mentioned domains for the specified target. Billed per request. |
| POST | v3/ai_optimization/llm_mentions/top_mentioned_domains_lite/live | write | ai optimization llm mentions | Get AI Optimization LLM mentions top mentioned domains lite results in real time. Billed per request. |
| POST | v3/ai_optimization/llm_mentions/top_mentioned_pages/live | write | ai optimization llm mentions | Live LLM Mentions Top Mentioned Pages endpoint provides aggregated LLM mentions metrics grouped by the most frequently mentioned pages for the specified target. Billed per request. |
| POST | v3/ai_optimization/llm_mentions/top_mentioned_pages_lite/live | write | ai optimization llm mentions | Get AI Optimization LLM mentions top mentioned pages lite results in real time. Billed per request. |
| POST | v3/ai_optimization/perplexity/llm_responses/live | write | ai optimization perplexity | Live Perplexity LLM Responses endpoint allows you to retrieve structured responses from a specific Perplexity AI model, based on the input parameters. Billed per request. |
| GET | v3/ai_optimization/perplexity/llm_responses/models | read | ai optimization perplexity | You will receive the list of available Perplexity AI models by calling this API. |
| POST | v3/app_data/errors | read | app data | List App Data tasks that returned errors. |
| POST | v3/app_data/id_list | read | app data | List App Data task IDs created in a time range. |
| GET | v3/app_data/tasks_ready | read | app data | List completed App Data tasks whose results are ready. |
| GET | v3/app_data/apple/app_info/task_get/advanced/{id} | read | app data apple | Get the results of an App Data Apple app info task (advanced). |
| POST | v3/app_data/apple/app_info/task_post | write | app data apple | Create App Data Apple app info tasks. Billed per task. |
| GET | v3/app_data/apple/app_info/tasks_ready | read | app data apple | List completed App Data Apple app info tasks whose results are ready. |
| GET | v3/app_data/apple/app_list/task_get/advanced/{id} | read | app data apple | Get the results of an App Data Apple app list task (advanced). |
| POST | v3/app_data/apple/app_list/task_post | write | app data apple | Create App Data Apple app list tasks. Billed per task. |
| GET | v3/app_data/apple/app_list/tasks_ready | read | app data apple | List completed App Data Apple app list tasks whose results are ready. |
| GET | v3/app_data/apple/app_listings/categories | read | app data apple | List the categories App Data Apple app listings supports. |
| POST | v3/app_data/apple/app_listings/search/live | write | app data apple | This endpoint will provide you with a list of apps published on App Store along with additional information: its ID, icon, reviews count, rating, price, and other data. Billed per request. |
| GET | v3/app_data/apple/app_reviews/task_get/advanced/{id} | read | app data apple | Get the results of an App Data Apple app reviews task (advanced). |
| POST | v3/app_data/apple/app_reviews/task_post | write | app data apple | Create App Data Apple app reviews tasks. Billed per task. |
| GET | v3/app_data/apple/app_reviews/tasks_ready | read | app data apple | List completed App Data Apple app reviews tasks whose results are ready. |
| GET | v3/app_data/apple/app_searches/task_get/advanced/{id} | read | app data apple | Get the results of an App Data Apple app searches task (advanced). |
| POST | v3/app_data/apple/app_searches/task_post | write | app data apple | Create App Data Apple app searches tasks. Billed per task. |
| GET | v3/app_data/apple/app_searches/tasks_ready | read | app data apple | List completed App Data Apple app searches tasks whose results are ready. |
| GET | v3/app_data/apple/categories | read | app data apple | List the categories App Data Apple supports. |
| GET | v3/app_data/apple/languages | read | app data apple | List the languages App Data Apple supports. |
| GET | v3/app_data/apple/locations | read | app data apple | List the locations App Data Apple supports. |
| GET | v3/app_data/google/app_info/task_get/advanced/{id} | read | app data google | Get the results of an App Data Google app info task (advanced). |
| GET | v3/app_data/google/app_info/task_get/html/{id} | read | app data google | Get the results of an App Data Google app info task (html). |
| POST | v3/app_data/google/app_info/task_post | write | app data google | Create App Data Google app info tasks. Billed per task. |
| GET | v3/app_data/google/app_info/tasks_ready | read | app data google | List completed App Data Google app info tasks whose results are ready. |
| GET | v3/app_data/google/app_list/task_get/advanced/{id} | read | app data google | Get the results of an App Data Google app list task (advanced). |
| GET | v3/app_data/google/app_list/task_get/html/{id} | read | app data google | Get the results of an App Data Google app list task (html). |
| POST | v3/app_data/google/app_list/task_post | write | app data google | Create App Data Google app list tasks. Billed per task. |
| GET | v3/app_data/google/app_list/tasks_ready | read | app data google | List completed App Data Google app list tasks whose results are ready. |
| GET | v3/app_data/google/app_listings/categories | read | app data google | List the categories App Data Google app listings supports. |
| POST | v3/app_data/google/app_listings/search/live | write | app data google | This endpoint will provide you with a list of apps published on Google Play along with additional information: its ID, icon, reviews count, rating, price, and other data. Billed per request. |
| GET | v3/app_data/google/app_reviews/task_get/advanced/{id} | read | app data google | Get the results of an App Data Google app reviews task (advanced). |
| GET | v3/app_data/google/app_reviews/task_get/html/{id} | read | app data google | Get the results of an App Data Google app reviews task (html). |
| POST | v3/app_data/google/app_reviews/task_post | write | app data google | Create App Data Google app reviews tasks. Billed per task. |
| GET | v3/app_data/google/app_reviews/tasks_ready | read | app data google | List completed App Data Google app reviews tasks whose results are ready. |
| GET | v3/app_data/google/app_searches/task_get/advanced/{id} | read | app data google | Get the results of an App Data Google app searches task (advanced). |
| GET | v3/app_data/google/app_searches/task_get/html/{id} | read | app data google | Get the results of an App Data Google app searches task (html). |
| POST | v3/app_data/google/app_searches/task_post | write | app data google | Create App Data Google app searches tasks. Billed per task. |
| GET | v3/app_data/google/app_searches/tasks_ready | read | app data google | List completed App Data Google app searches tasks whose results are ready. |
| GET | v3/app_data/google/categories | read | app data google | List the categories App Data Google supports. |
| GET | v3/app_data/google/languages | read | app data google | List the languages App Data Google supports. |
| GET | v3/app_data/google/locations | read | app data google | List the locations App Data Google supports. |
| GET | v3/app_data/google/locations/{id} | read | app data google | List the locations App Data Google supports. |
| GET | v3/appendix/errors | read | appendix | List the error codes the API returns, or the tasks that failed with them. |
| GET | v3/appendix/status | read | appendix | Get the status of each DataForSEO API. |
| GET | v3/appendix/user_data | read | appendix | Get your account login, balance, prices, and limits. Free. |
| POST | v3/appendix/webhook_resend | write | appendix | Using this endpoint you can resend webhooks (pingbacks and postbacks) for up to 100 specified tasks. |
| POST | v3/backlinks/anchors/live | write | backlinks | This endpoint will provide you with a detailed overview of anchors used when linking to the specified website with relevant backlink data for each of them. Billed per request. |
| GET | v3/backlinks/available_filters | read | backlinks | List the filters Backlinks endpoints accept. |
| POST | v3/backlinks/backlinks/live | write | backlinks | This endpoint will provide you with a list of backlinks and relevant data for the specified domain, subdomain, or webpage. Billed per request. |
| POST | v3/backlinks/bulk_backlinks/live | write | backlinks | This endpoint will provide you with the number of backlinks pointing to domains, subdomains, and pages specified in the targets array. Billed per request. |
| POST | v3/backlinks/bulk_new_lost_backlinks/live | write | backlinks | This endpoint will provide you with the number of new and lost backlinks for the domains, subdomains, and pages specified in the targets array. Billed per request. |
| POST | v3/backlinks/bulk_new_lost_referring_domains/live | write | backlinks | This endpoint will provide you with the number of referring domains pointing to the domains, subdomains and pages specified in the targets array. Billed per request. |
| POST | v3/backlinks/bulk_pages_summary/live | write | backlinks | This endpoint will provide you with a comprehensive overview of backlinks and related data for a bulk of up to 1000 pages, domains, or subdomains. Billed per request. |
| POST | v3/backlinks/bulk_ranks/live | write | backlinks | This endpoint will provide you with rank scores of the domains, subdomains, and pages specified in the targets array. Billed per request. |
| POST | v3/backlinks/bulk_referring_domains/live | write | backlinks | This endpoint will provide you with the number of referring domains pointing to domains, subdomains, and pages specified in the targets array. Billed per request. |
| POST | v3/backlinks/bulk_spam_score/live | write | backlinks | This endpoint will provide you with spam scores of the domains, subdomains, and pages you specified in the targets array. Billed per request. |
| POST | v3/backlinks/competitors/live | write | backlinks | This endpoint will provide you with a list of competitors that share some part of the backlink profile with a target website, along with a number of backlink intersections and the rank of every competing website. Billed per request. |
| POST | v3/backlinks/domain_intersection/live | write | backlinks | This endpoint will provide you with the list of domains pointing to the specified websites. Billed per request. |
| POST | v3/backlinks/domain_pages/live | write | backlinks | This endpoint will provide you with a detailed overview of domain pages with backlink data for each page. Billed per request. |
| POST | v3/backlinks/domain_pages_summary/live | write | backlinks | This endpoint will provide you with detailed summary data on all backlinks and related metrics for each page of the target domain or subdomain you specify. Billed per request. |
| POST | v3/backlinks/errors | read | backlinks | List Backlinks tasks that returned errors. |
| POST | v3/backlinks/history/live | write | backlinks | This endpoint will provide you with historical backlinks data back to the beginning of 2019. Billed per request. |
| POST | v3/backlinks/id_list | read | backlinks | List Backlinks task IDs created in a time range. |
| GET | v3/backlinks/index | read | backlinks | This endpoint will provide you with the total number of backlinks, domains, and pages our database contains for the moment when you make a request. |
| POST | v3/backlinks/page_intersection/live | write | backlinks | This endpoint will provide you with the list of referring pages pointing to the specified targets. Billed per request. |
| POST | v3/backlinks/referring_domains/live | write | backlinks | This endpoint will provide you with a detailed overview of referring domains pointing to the target you specify. Billed per request. |
| POST | v3/backlinks/referring_networks/live | write | backlinks | This endpoint will provide you with a detailed overview of referring IPs and subnets pointing to the target you specify. Billed per request. |
| POST | v3/backlinks/summary/live | write | backlinks | This endpoint will provide you with an overview of backlinks data available for a given domain, subdomain, or webpage. Billed per request. |
| POST | v3/backlinks/timeseries_new_lost_summary/live | write | backlinks | This endpoint will provide you with the number of new and lost backlinks and referring domains for the domain specified in the target field. Billed per request. |
| POST | v3/backlinks/timeseries_summary/live | write | backlinks | This endpoint will provide you with an overview of backlink data for the target domain available during a period between the two indicated dates. Billed per request. |
| POST | v3/business_data/errors | read | business data | List Business Data tasks that returned errors. |
| POST | v3/business_data/id_list | read | business data | List Business Data task IDs created in a time range. |
| GET | v3/business_data/tasks_ready | read | business data | List completed Business Data tasks whose results are ready. |
| GET | v3/business_data/business_listings/available_filters | read | business data business listings | List the filters Business Data business listings endpoints accept. |
| GET | v3/business_data/business_listings/categories | read | business data business listings | List the categories Business Data business listings supports. |
| POST | v3/business_data/business_listings/categories_aggregation/live | write | business data business listings | Business Listings Categories Aggregation endpoint provides results containing information about groups of related categories along with the number of entities in each category. Billed per request. |
| GET | v3/business_data/business_listings/locations | read | business data business listings | List the locations Business Data business listings supports. |
| POST | v3/business_data/business_listings/search/live | write | business data business listings | Business Listings Search API provides results containing information about business entities listed on Google Maps in the specified categories. Billed per request. |
| GET | v3/business_data/google/extended_reviews/task_get/{id} | read | business data google | Get the results of a Business Data Google extended reviews task. |
| POST | v3/business_data/google/extended_reviews/task_post | write | business data google | Create Business Data Google extended reviews tasks. Billed per task. |
| GET | v3/business_data/google/extended_reviews/tasks_ready | read | business data google | List completed Business Data Google extended reviews tasks whose results are ready. |
| POST | v3/business_data/google/hotel_info/live/advanced | write | business data google | Get Business Data Google hotel info results in real time. Billed per request. |
| POST | v3/business_data/google/hotel_info/live/html | write | business data google | Get Business Data Google hotel info results in real time. Billed per request. |
| GET | v3/business_data/google/hotel_info/task_get/advanced/{id} | read | business data google | Get the results of a Business Data Google hotel info task (advanced). |
| GET | v3/business_data/google/hotel_info/task_get/html/{id} | read | business data google | Get the results of a Business Data Google hotel info task (html). |
| POST | v3/business_data/google/hotel_info/task_post | write | business data google | Create Business Data Google hotel info tasks. Billed per task. |
| GET | v3/business_data/google/hotel_info/tasks_ready | read | business data google | List completed Business Data Google hotel info tasks whose results are ready. |
| POST | v3/business_data/google/hotel_searches/live | write | business data google | Hotel Searches API provides results containing information about different hotels listed on Google Hotels. Billed per request. |
| GET | v3/business_data/google/hotel_searches/task_get/{id} | read | business data google | Get the results of a Business Data Google hotel searches task. |
| POST | v3/business_data/google/hotel_searches/task_post | write | business data google | Create Business Data Google hotel searches tasks. Billed per task. |
| GET | v3/business_data/google/hotel_searches/tasks_ready | read | business data google | List completed Business Data Google hotel searches tasks whose results are ready. |
| GET | v3/business_data/google/languages | read | business data google | List the languages Business Data Google supports. |
| GET | v3/business_data/google/locations | read | business data google | List the locations Business Data Google supports. |
| GET | v3/business_data/google/locations/{id} | read | business data google | List the locations Business Data Google supports. |
| POST | v3/business_data/google/my_business_info/live | write | business data google | Business Data API provides results containing information about specific business entity from Google. Billed per request. |
| GET | v3/business_data/google/my_business_info/task_get/{id} | read | business data google | Get the results of a Business Data Google my business info task. |
| POST | v3/business_data/google/my_business_info/task_post | write | business data google | Create Business Data Google my business info tasks. Billed per task. |
| GET | v3/business_data/google/my_business_info/tasks_ready | read | business data google | List completed Business Data Google my business info tasks whose results are ready. |
| GET | v3/business_data/google/my_business_updates/task_get/{id} | read | business data google | Get the results of a Business Data Google my business updates task. |
| POST | v3/business_data/google/my_business_updates/task_post | write | business data google | Create Business Data Google my business updates tasks. Billed per task. |
| GET | v3/business_data/google/my_business_updates/tasks_ready | read | business data google | List completed Business Data Google my business updates tasks whose results are ready. |
| POST | v3/business_data/google/questions_and_answers/live | write | business data google | This endpoint will provide you with a detailed overview of questions and answers associated with a specific business entity listed on Google My Business. Billed per request. |
| GET | v3/business_data/google/questions_and_answers/task_get/{id} | read | business data google | Get the results of a Business Data Google questions and answers task. |
| POST | v3/business_data/google/questions_and_answers/task_post | write | business data google | Create Business Data Google questions and answers tasks. Billed per task. |
| GET | v3/business_data/google/questions_and_answers/tasks_ready | read | business data google | List completed Business Data Google questions and answers tasks whose results are ready. |
| GET | v3/business_data/google/reviews/task_get/{id} | read | business data google | Get the results of a Business Data Google reviews task. |
| POST | v3/business_data/google/reviews/task_post | write | business data google | Create Business Data Google reviews tasks. Billed per task. |
| GET | v3/business_data/google/reviews/tasks_ready | read | business data google | List completed Business Data Google reviews tasks whose results are ready. |
| GET | v3/business_data/tripadvisor/languages | read | business data tripadvisor | List the languages Business Data Tripadvisor supports. |
| GET | v3/business_data/tripadvisor/locations | read | business data tripadvisor | List the locations Business Data Tripadvisor supports. |
| GET | v3/business_data/tripadvisor/locations/{id} | read | business data tripadvisor | List the locations Business Data Tripadvisor supports. |
| GET | v3/business_data/tripadvisor/reviews/task_get/{id} | read | business data tripadvisor | Get the results of a Business Data Tripadvisor reviews task. |
| POST | v3/business_data/tripadvisor/reviews/task_post | write | business data tripadvisor | Create Business Data Tripadvisor reviews tasks. Billed per task. |
| GET | v3/business_data/tripadvisor/reviews/tasks_ready | read | business data tripadvisor | List completed Business Data Tripadvisor reviews tasks whose results are ready. |
| GET | v3/business_data/tripadvisor/search/task_get/{id} | read | business data tripadvisor | Get the results of a Business Data Tripadvisor search task. |
| POST | v3/business_data/tripadvisor/search/task_post | write | business data tripadvisor | Create Business Data Tripadvisor search tasks. Billed per task. |
| GET | v3/business_data/tripadvisor/search/tasks_ready | read | business data tripadvisor | List completed Business Data Tripadvisor search tasks whose results are ready. |
| GET | v3/business_data/trustpilot/reviews/task_get/{id} | read | business data trustpilot | Get the results of a Business Data Trustpilot reviews task. |
| POST | v3/business_data/trustpilot/reviews/task_post | write | business data trustpilot | Create Business Data Trustpilot reviews tasks. Billed per task. |
| GET | v3/business_data/trustpilot/reviews/tasks_ready | read | business data trustpilot | List completed Business Data Trustpilot reviews tasks whose results are ready. |
| GET | v3/business_data/trustpilot/search/task_get/{id} | read | business data trustpilot | Get the results of a Business Data Trustpilot search task. |
| POST | v3/business_data/trustpilot/search/task_post | write | business data trustpilot | Create Business Data Trustpilot search tasks. Billed per task. |
| GET | v3/business_data/trustpilot/search/tasks_ready | read | business data trustpilot | List completed Business Data Trustpilot search tasks whose results are ready. |
| GET | v3/content_analysis/available_filters | read | content analysis | List the filters Content Analysis endpoints accept. |
| GET | v3/content_analysis/categories | read | content analysis | List the categories Content Analysis supports. |
| POST | v3/content_analysis/category_trends/live | write | content analysis | This endpoint will provide you with data on all citations in the target category for the indicated date range. Billed per request. |
| POST | v3/content_analysis/id_list | read | content analysis | List Content Analysis task IDs created in a time range. |
| GET | v3/content_analysis/languages | read | content analysis | List the languages Content Analysis supports. |
| GET | v3/content_analysis/locations | read | content analysis | List the locations Content Analysis supports. |
| POST | v3/content_analysis/phrase_trends/live | write | content analysis | This endpoint will provide you with data on all citations of the target keyword for the indicated date range. Billed per request. |
| POST | v3/content_analysis/rating_distribution/live | write | content analysis | This endpoint will provide you with rating distribution data for the keyword and other parameters specified in the request. Billed per request. |
| POST | v3/content_analysis/search/live | write | content analysis | This endpoint will provide you with detailed citation data available for the target keyword. Billed per request. |
| POST | v3/content_analysis/sentiment_analysis/live | write | content analysis | This endpoint will provide you with sentiment analysis data for the citations available for the target keyword. Billed per request. |
| POST | v3/content_analysis/summary/live | write | content analysis | This endpoint will provide you with an overview of citation data available for the target keyword. Billed per request. |
| POST | v3/domain_analytics/errors | read | domain analytics | List Domain Analytics tasks that returned errors. |
| POST | v3/domain_analytics/id_list | read | domain analytics | List Domain Analytics task IDs created in a time range. |
| POST | v3/domain_analytics/technologies/aggregation_technologies/live | write | domain analytics | The Aggregation Technologies endpoint will provide you with a list of the most popular technologies websites use alongside the technologies you specify. Billed per request. |
| GET | v3/domain_analytics/technologies/available_filters | read | domain analytics | List the filters Domain Analytics technologies endpoints accept. |
| POST | v3/domain_analytics/technologies/domain_technologies/live | write | domain analytics | Using this endpoint you will get a list of technologies used in a particular domain. Billed per request. |
| POST | v3/domain_analytics/technologies/domains_by_html_terms/live | write | domain analytics | This endpoint provides domains based on the HTML terms they use on their homepage. Billed per request. |
| POST | v3/domain_analytics/technologies/domains_by_technology/live | write | domain analytics | This endpoint provides domains based on the technology they use. Billed per request. |
| GET | v3/domain_analytics/technologies/languages | read | domain analytics | List the languages Domain Analytics technologies supports. |
| GET | v3/domain_analytics/technologies/locations | read | domain analytics | List the locations Domain Analytics technologies supports. |
| GET | v3/domain_analytics/technologies/technologies | read | domain analytics | This endpoint will provide you with the full list of available technologies structured by technology groups and categories each particular technology belongs to. |
| POST | v3/domain_analytics/technologies/technologies_summary/live | write | domain analytics | The Technologies Summary endpoint will provide you with the number of domains across different countries and languages that use the specified technology names, technology groups, or technology categories. Billed per request. |
| POST | v3/domain_analytics/technologies/technology_stats/live | write | domain analytics | The Technology Stats endpoint will provide you with historical data on the number of domains across different countries and languages that use the specified technology. Billed per request. |
| GET | v3/domain_analytics/whois/available_filters | read | domain analytics | List the filters Domain Analytics whois endpoints accept. |
| POST | v3/domain_analytics/whois/overview/live | write | domain analytics | This endpoint will provide you with Whois data enriched with backlink stats, and ranking and traffic info from organic and paid search results. Billed per request. |
| POST | v3/keywords_data/errors | read | keywords data | List Keywords Data tasks that returned errors. |
| POST | v3/keywords_data/id_list | read | keywords data | List Keywords Data task IDs created in a time range. |
| GET | v3/keywords_data/bing/audience_estimation/industries | read | keywords data bing | By calling this API you will receive the list of industries with industry_id supported by Bing Ads Audience Estimation endpoint. |
| GET | v3/keywords_data/bing/audience_estimation/job_functions | read | keywords data bing | By calling this API you will receive the list of job functions with job_function_id supported by Bing Ads Audience Estimation endpoint. |
| POST | v3/keywords_data/bing/audience_estimation/live | write | keywords data bing | This endpoint provides estimated audience size for an ad campaign based on specified targeting criteria. Billed per request. |
| GET | v3/keywords_data/bing/audience_estimation/task_get/{id} | read | keywords data bing | Get the results of a Keywords Data Bing audience estimation task. |
| POST | v3/keywords_data/bing/audience_estimation/task_post | write | keywords data bing | Create Keywords Data Bing audience estimation tasks. Billed per task. |
| GET | v3/keywords_data/bing/audience_estimation/tasks_ready | read | keywords data bing | List completed Keywords Data Bing audience estimation tasks whose results are ready. |
| POST | v3/keywords_data/bing/keyword_performance/live | write | keywords data bing | You can receive a set of keyword performance stats for a group of keywords depending on the specified match type, location and language parameters. Billed per request. |
| GET | v3/keywords_data/bing/keyword_performance/locations_and_languages | read | keywords data bing | List the locations and languages Keywords Data Bing keyword performance supports. |
| GET | v3/keywords_data/bing/keyword_performance/task_get/{id} | read | keywords data bing | Get the results of a Keywords Data Bing keyword performance task. |
| POST | v3/keywords_data/bing/keyword_performance/task_post | write | keywords data bing | Create Keywords Data Bing keyword performance tasks. Billed per task. |
| GET | v3/keywords_data/bing/keyword_performance/tasks_ready | read | keywords data bing | List completed Keywords Data Bing keyword performance tasks whose results are ready. |
| POST | v3/keywords_data/bing/keywords_for_keywords/live | write | keywords data bing | This endpoint will select the relevant keywords for the specified ones. Billed per request. |
| GET | v3/keywords_data/bing/keywords_for_keywords/task_get/{id} | read | keywords data bing | Get the results of a Keywords Data Bing keywords for keywords task. |
| POST | v3/keywords_data/bing/keywords_for_keywords/task_post | write | keywords data bing | Create Keywords Data Bing keywords for keywords tasks. Billed per task. |
| GET | v3/keywords_data/bing/keywords_for_keywords/tasks_ready | read | keywords data bing | List completed Keywords Data Bing keywords for keywords tasks whose results are ready. |
| POST | v3/keywords_data/bing/keywords_for_site/live | write | keywords data bing | Get Keywords Data Bing keywords for site results in real time. Billed per request. |
| GET | v3/keywords_data/bing/keywords_for_site/task_get/{id} | read | keywords data bing | Get the results of a Keywords Data Bing keywords for site task. |
| POST | v3/keywords_data/bing/keywords_for_site/task_post | write | keywords data bing | Create Keywords Data Bing keywords for site tasks. Billed per task. |
| GET | v3/keywords_data/bing/keywords_for_site/tasks_ready | read | keywords data bing | List completed Keywords Data Bing keywords for site tasks whose results are ready. |
| GET | v3/keywords_data/bing/languages | read | keywords data bing | List the languages Keywords Data Bing supports. |
| GET | v3/keywords_data/bing/locations | read | keywords data bing | List the locations Keywords Data Bing supports. |
| POST | v3/keywords_data/bing/search_volume/live | write | keywords data bing | Get Keywords Data Bing search volume results in real time. Billed per request. |
| GET | v3/keywords_data/bing/search_volume/task_get/{id} | read | keywords data bing | Get the results of a Keywords Data Bing search volume task. |
| POST | v3/keywords_data/bing/search_volume/task_post | write | keywords data bing | Create Keywords Data Bing search volume tasks. Billed per task. |
| GET | v3/keywords_data/bing/search_volume/tasks_ready | read | keywords data bing | List completed Keywords Data Bing search volume tasks whose results are ready. |
| POST | v3/keywords_data/bing/search_volume_history/live | write | keywords data bing | This endpoint will provide you with historical search volume data for up to 1000 keywords in one request. Billed per request. |
| GET | v3/keywords_data/bing/search_volume_history/locations_and_languages | read | keywords data bing | List the locations and languages Keywords Data Bing search volume history supports. |
| GET | v3/keywords_data/bing/search_volume_history/task_get/{id} | read | keywords data bing | Get the results of a Keywords Data Bing search volume history task. |
| POST | v3/keywords_data/bing/search_volume_history/task_post | write | keywords data bing | Create Keywords Data Bing search volume history tasks. Billed per task. |
| GET | v3/keywords_data/bing/search_volume_history/tasks_ready | read | keywords data bing | List completed Keywords Data Bing search volume history tasks whose results are ready. |
| POST | v3/keywords_data/clickstream_data/bulk_search_volume/live | write | keywords data clickstream data | The Bulk Clickstream Search Volume endpoint of DataForSEO Keywords Data API is designed to provide clickstream-based search volume data for up to 1000 keywords in a single Live request. Billed per request. |
| POST | v3/keywords_data/clickstream_data/dataforseo_search_volume/live | write | keywords data clickstream data | Get Keywords Data clickstream data dataforseo search volume results in real time. Billed per request. |
| POST | v3/keywords_data/clickstream_data/global_search_volume/live | write | keywords data clickstream data | The Clickstream Global Search Volume endpoint of DataForSEO Keywords Data API is designed to provide clickstream-based search volume data for up to 1000 keywords in a single Live request. Billed per request. |
| GET | v3/keywords_data/clickstream_data/locations_and_languages | read | keywords data clickstream data | List the locations and languages Keywords Data clickstream data supports. |
| POST | v3/keywords_data/dataforseo_trends/demography/live | write | keywords data dataforseo trends | This endpoint will provide you with the demographic breakdown (by age and gender) of keyword popularity per each specified term based on DataForSEO Trends data. Billed per request. |
| POST | v3/keywords_data/dataforseo_trends/explore/live | write | keywords data dataforseo trends | This endpoint will provide you with the keyword popularity data from DataForSEO Trends. Billed per request. |
| GET | v3/keywords_data/dataforseo_trends/locations | read | keywords data dataforseo trends | List the locations Keywords Data DataForSEO Trends supports. |
| GET | v3/keywords_data/dataforseo_trends/locations/{id} | read | keywords data dataforseo trends | List the locations Keywords Data DataForSEO Trends supports. |
| POST | v3/keywords_data/dataforseo_trends/merged_data/live | write | keywords data dataforseo trends | This endpoint will provide you with the keyword popularity data from DataForSEO Trends. Billed per request. |
| POST | v3/keywords_data/dataforseo_trends/subregion_interests/live | write | keywords data dataforseo trends | This endpoint will provide you with location-specific keyword popularity data from DataForSEO Trends. Billed per request. |
| POST | v3/keywords_data/google_ads/ad_traffic_by_keywords/live | write | keywords data google ads | Get Keywords Data Google Ads ad traffic by keywords results in real time. Billed per request. |
| GET | v3/keywords_data/google_ads/ad_traffic_by_keywords/task_get/{id} | read | keywords data google ads | Get the results of a Keywords Data Google Ads ad traffic by keywords task. |
| POST | v3/keywords_data/google_ads/ad_traffic_by_keywords/task_post | write | keywords data google ads | Create Keywords Data Google Ads ad traffic by keywords tasks. Billed per task. |
| GET | v3/keywords_data/google_ads/ad_traffic_by_keywords/tasks_ready | read | keywords data google ads | List completed Keywords Data Google Ads ad traffic by keywords tasks whose results are ready. |
| POST | v3/keywords_data/google_ads/keywords_for_keywords/live | write | keywords data google ads | Note that Google Ads Keywords Data API is based on the latest version of the Google Ads API that has replaced legacy Google AdWords API. Billed per request. |
| GET | v3/keywords_data/google_ads/keywords_for_keywords/task_get/{id} | read | keywords data google ads | Get the results of a Keywords Data Google Ads keywords for keywords task. |
| POST | v3/keywords_data/google_ads/keywords_for_keywords/task_post | write | keywords data google ads | Create Keywords Data Google Ads keywords for keywords tasks. Billed per task. |
| GET | v3/keywords_data/google_ads/keywords_for_keywords/tasks_ready | read | keywords data google ads | List completed Keywords Data Google Ads keywords for keywords tasks whose results are ready. |
| POST | v3/keywords_data/google_ads/keywords_for_site/live | write | keywords data google ads | Note that Google Ads Keywords Data API is based on the latest version of the Google Ads API that has replaced legacy Google AdWords API. Billed per request. |
| GET | v3/keywords_data/google_ads/keywords_for_site/task_get/{id} | read | keywords data google ads | Get the results of a Keywords Data Google Ads keywords for site task. |
| POST | v3/keywords_data/google_ads/keywords_for_site/task_post | write | keywords data google ads | Create Keywords Data Google Ads keywords for site tasks. Billed per task. |
| GET | v3/keywords_data/google_ads/keywords_for_site/tasks_ready | read | keywords data google ads | List completed Keywords Data Google Ads keywords for site tasks whose results are ready. |
| GET | v3/keywords_data/google_ads/languages | read | keywords data google ads | List the languages Keywords Data Google Ads supports. |
| GET | v3/keywords_data/google_ads/locations | read | keywords data google ads | List the locations Keywords Data Google Ads supports. |
| GET | v3/keywords_data/google_ads/locations/{id} | read | keywords data google ads | List the locations Keywords Data Google Ads supports. |
| POST | v3/keywords_data/google_ads/search_volume/live | write | keywords data google ads | Note that Google Ads Keywords Data API is based on the latest version of the Google Ads API that has replaced legacy Google AdWords API. Billed per request. |
| GET | v3/keywords_data/google_ads/search_volume/task_get/{id} | read | keywords data google ads | Get the results of a Keywords Data Google Ads search volume task. |
| POST | v3/keywords_data/google_ads/search_volume/task_post | write | keywords data google ads | Create Keywords Data Google Ads search volume tasks. Billed per task. |
| GET | v3/keywords_data/google_ads/search_volume/tasks_ready | read | keywords data google ads | List completed Keywords Data Google Ads search volume tasks whose results are ready. |
| GET | v3/keywords_data/google_ads/status | read | keywords data google ads | Get Keywords Data Google Ads database update status. |
| GET | v3/keywords_data/google_trends/categories | read | keywords data google trends | List the categories Keywords Data Google Trends supports. |
| POST | v3/keywords_data/google_trends/explore/live | write | keywords data google trends | This endpoint will provide you with the keyword popularity data from the ‘Explore’ feature of Google Trends. Billed per request. |
| GET | v3/keywords_data/google_trends/explore/task_get/{id} | read | keywords data google trends | Get the results of a Keywords Data Google Trends explore task. |
| POST | v3/keywords_data/google_trends/explore/task_post | write | keywords data google trends | Create Keywords Data Google Trends explore tasks. Billed per task. |
| GET | v3/keywords_data/google_trends/explore/tasks_ready | read | keywords data google trends | List completed Keywords Data Google Trends explore tasks whose results are ready. |
| GET | v3/keywords_data/google_trends/languages | read | keywords data google trends | List the languages Keywords Data Google Trends supports. |
| GET | v3/keywords_data/google_trends/locations | read | keywords data google trends | List the locations Keywords Data Google Trends supports. |
| GET | v3/keywords_data/google_trends/locations/{id} | read | keywords data google trends | List the locations Keywords Data Google Trends supports. |
| GET | v3/dataforseo_labs/available_filters | read | labs | List the filters Labs endpoints accept. |
| GET | v3/dataforseo_labs/categories | read | labs | List the categories Labs supports. |
| POST | v3/dataforseo_labs/errors | read | labs | List Labs tasks that returned errors. |
| POST | v3/dataforseo_labs/id_list | read | labs | List Labs task IDs created in a time range. |
| GET | v3/dataforseo_labs/locations_and_languages | read | labs | List the locations and languages Labs supports. |
| GET | v3/dataforseo_labs/status | read | labs | Get Labs database update status. |
| POST | v3/dataforseo_labs/amazon/bulk_search_volume/live | write | labs amazon | This endpoint will provide you with search volume values for a maximum of 1,000 keywords in one API request. Billed per request. |
| POST | v3/dataforseo_labs/amazon/product_competitors/live | write | labs amazon | This endpoint will provide you with a list of products that intersect with a target asin in Amazon SERPs. Billed per request. |
| POST | v3/dataforseo_labs/amazon/product_keyword_intersections/live | write | labs amazon | This endpoint will provide you with a list of keywords for which the target products intersect in Amazon SERP. Billed per request. |
| POST | v3/dataforseo_labs/amazon/product_rank_overview/live | write | labs amazon | This endpoint will provide you with ranking data from organic and paid Amazon SERPs for the target products. Billed per request. |
| POST | v3/dataforseo_labs/amazon/ranked_keywords/live | write | labs amazon | This endpoint will provide you with a list of keywords the target product ranks for on Amazon. Billed per request. |
| POST | v3/dataforseo_labs/amazon/related_keywords/live | write | labs amazon | The Related Keywords endpoint provides keywords appearing in the “Related Searches” section on Amazon. Billed per request. |
| POST | v3/dataforseo_labs/apple/app_competitors/live | write | labs apple | This endpoint will provide you with a list of mobile applications that intersect with the target app for its ranking keywords on App Store. Billed per request. |
| POST | v3/dataforseo_labs/apple/app_intersection/live | write | labs apple | This endpoint will provide you with a list of keywords for which the mobile applications specified in the app_ids object rank within the same App Store SERP. Billed per request. |
| POST | v3/dataforseo_labs/apple/bulk_app_metrics/live | write | labs apple | This endpoint will provide you with ranking metrics for up to 1000 App Store applications. Billed per request. |
| POST | v3/dataforseo_labs/apple/keywords_for_app/live | write | labs apple | This endpoint will provide you with a list of keywords for which the target app ranks on App Store. Billed per request. |
| POST | v3/dataforseo_labs/google/app_competitors/live | write | labs google | This endpoint will provide you with a list of mobile applications that intersect with the target app for its ranking keywords on Google Play. Billed per request. |
| POST | v3/dataforseo_labs/google/app_intersection/live | write | labs google | This endpoint will provide you with a list of keywords for which the mobile applications specified in the app_ids object rank within the same Google Play SERP. Billed per request. |
| GET | v3/dataforseo_labs/google/available_history | read | labs google | By calling this endpoint, you will find obtain a list of dates available for setting in the first_date and second_date fields of the Domain Metrics by Categories endpoint. |
| POST | v3/dataforseo_labs/google/bulk_app_metrics/live | write | labs google | This endpoint will provide you with ranking metrics for up to 1000 Google Play applications. Billed per request. |
| POST | v3/dataforseo_labs/google/bulk_keyword_difficulty/live | write | labs google | This endpoint will provide you with the Keyword Difficulty metric for a maximum of 1,000 keywords in one API request. Billed per request. |
| POST | v3/dataforseo_labs/google/bulk_traffic_estimation/live | write | labs google | This endpoint will provide you with estimated monthly traffic volumes for up to 1,000 domains, subdomains, or webpages. Billed per request. |
| POST | v3/dataforseo_labs/google/categories_for_domain/live | write | labs google | This endpoint will provide you with Google product or service categories that include keywords the domain ranks for in search. Billed per request. |
| GET | v3/dataforseo_labs/google/categories_for_keywords/languages | read | labs google | List the languages Labs Google categories for keywords supports. |
| POST | v3/dataforseo_labs/google/categories_for_keywords/live | write | labs google | This endpoint will provide you with Google product and service categories related for each specified keyword. Billed per request. |
| POST | v3/dataforseo_labs/google/competitors_domain/live | write | labs google | This endpoint will provide you with a full overview of ranking and traffic data of the competitor domains from organic and paid search. Billed per request. |
| POST | v3/dataforseo_labs/google/domain_intersection/live | write | labs google | This endpoint will provide you with the keywords for which both specified domains rank within the same SERP. Billed per request. |
| POST | v3/dataforseo_labs/google/domain_metrics_by_categories/live | write | labs google | This endpoint will provide you with dynamics of change in metrics of domains relevant to the specified product and service categories. Billed per request. |
| POST | v3/dataforseo_labs/google/domain_rank_overview/live | write | labs google | This endpoint will provide you with ranking and traffic data from organic and paid search for the specified domain. Billed per request. |
| POST | v3/dataforseo_labs/google/historical_bulk_traffic_estimation/live | write | labs google | This endpoint will provide you with historical monthly traffic volumes for up to 1,000 domains collected within the specified time range through October 2020. Billed per request. |
| POST | v3/dataforseo_labs/google/historical_keyword_data/live | write | labs google | This endpoint provides Google historical keyword data for specified keywords, including search volume, cost-per-click, competition values for paid search, monthly searches, and search volume trends. Billed per request. |
| POST | v3/dataforseo_labs/google/historical_rank_overview/live | write | labs google | This endpoint will provide you with historical data on rankings and traffic of the specified domain, such as domain ranking distribution in SERPs and estimated monthly traffic volume for both organic and paid results. Billed per request. |
| POST | v3/dataforseo_labs/google/historical_search_volume/live | write | labs google | This endpoint will provide you with Google historical search volume, current cost-per-click, and competition values for paid search, as well as SERP info. Billed per request. |
| POST | v3/dataforseo_labs/google/historical_serps/live | write | labs google | This endpoint will provide you with Google SERPs collected within the specified time frame. Billed per request. |
| POST | v3/dataforseo_labs/google/keyword_ideas/live | write | labs google | The Keyword Ideas endpoint provides search terms that are relevant to the product or service categories of the specified keywords. Billed per request. |
| POST | v3/dataforseo_labs/google/keyword_overview/live | write | labs google | This endpoint provides Google keyword data for specified keywords. Billed per request. |
| POST | v3/dataforseo_labs/google/keyword_suggestions/live | write | labs google | The Keyword Suggestions endpoint provides search queries that include the specified seed keyword. Billed per request. |
| POST | v3/dataforseo_labs/google/keywords_for_app/live | write | labs google | This endpoint will provide you with a list of keywords for which the target app ranks on Google Play. Billed per request. |
| POST | v3/dataforseo_labs/google/keywords_for_categories/live | write | labs google | This endpoint will provide you with a list of keywords relevant to the specified product categories. Billed per request. |
| POST | v3/dataforseo_labs/google/keywords_for_site/live | write | labs google | The Keywords For Site endpoint will provide you with a list of keywords relevant to the target domain, subdomain, or webpage. Billed per request. |
| POST | v3/dataforseo_labs/google/page_intersection/live | write | labs google | This endpoint will provide you with the keywords for which specified pages rank within the same SERP. Billed per request. |
| POST | v3/dataforseo_labs/google/ranked_keywords/live | write | labs google | This endpoint will provide you with the list of keywords that any domain, subdomain, or webpage is ranking for. Billed per request. |
| POST | v3/dataforseo_labs/google/related_keywords/live | write | labs google | The Related Keywords endpoint provides keywords appearing in the “Searches Related to” SERP element. Billed per request. |
| POST | v3/dataforseo_labs/google/relevant_pages/live | write | labs google | Get Labs Google relevant pages results in real time. Billed per request. |
| POST | v3/dataforseo_labs/google/search_intent/live | write | labs google | This endpoint will provide you with search intent data for up to 1,000 keywords. Billed per request. |
| POST | v3/dataforseo_labs/google/serp_competitors/live | write | labs google | This endpoint will provide you with a list of domains ranking for the keywords you specify. Billed per request. |
| POST | v3/dataforseo_labs/google/subdomains/live | write | labs google | This endpoint will provide you with a list of subdomains of the specified domain, along with the ranking distribution across organic and paid search. Billed per request. |
| POST | v3/dataforseo_labs/google/top_searches/live | write | labs google | The Top Searches endpoint of DataForSEO Labs API can provide you with over 7 billion keywords from the DataForSEO Keyword Database. Billed per request. |
| POST | v3/merchant/errors | read | merchant | List Merchant tasks that returned errors. |
| POST | v3/merchant/id_list | read | merchant | List Merchant task IDs created in a time range. |
| GET | v3/merchant/tasks_ready | read | merchant | List completed Merchant tasks whose results are ready. |
| POST | v3/merchant/amazon/asin/live/advanced | write | merchant amazon | This endpoint will provide you with a full list of ASINs assigned to different modifications of a product. Billed per request. |
| POST | v3/merchant/amazon/asin/live/html | write | merchant amazon | This endpoint will provide you with the results in the HTML format. Billed per request. |
| GET | v3/merchant/amazon/asin/task_get/advanced/{id} | read | merchant amazon | Get the results of a Merchant Amazon asin task (advanced). |
| GET | v3/merchant/amazon/asin/task_get/html/{id} | read | merchant amazon | Get the results of a Merchant Amazon asin task (html). |
| POST | v3/merchant/amazon/asin/task_post | write | merchant amazon | Create Merchant Amazon asin tasks. Billed per task. |
| GET | v3/merchant/amazon/asin/tasks_ready | read | merchant amazon | List completed Merchant Amazon asin tasks whose results are ready. |
| GET | v3/merchant/amazon/languages | read | merchant amazon | List the languages Merchant Amazon supports. |
| GET | v3/merchant/amazon/locations | read | merchant amazon | List the locations Merchant Amazon supports. |
| GET | v3/merchant/amazon/locations/{id} | read | merchant amazon | List the locations Merchant Amazon supports. |
| POST | v3/merchant/amazon/products/live/advanced | write | merchant amazon | This endpoint provides results from Amazon product listings according to the specified keyword (product name), location, and language parameters. Billed per request. |
| POST | v3/merchant/amazon/products/live/html | write | merchant amazon | This endpoint provides results in the HTML format. Billed per request. |
| GET | v3/merchant/amazon/products/task_get/advanced/{id} | read | merchant amazon | Get the results of a Merchant Amazon products task (advanced). |
| GET | v3/merchant/amazon/products/task_get/html/{id} | read | merchant amazon | Get the results of a Merchant Amazon products task (html). |
| POST | v3/merchant/amazon/products/task_post | write | merchant amazon | Create Merchant Amazon products tasks. Billed per task. |
| GET | v3/merchant/amazon/products/tasks_ready | read | merchant amazon | List completed Merchant Amazon products tasks whose results are ready. |
| POST | v3/merchant/amazon/sellers/live/advanced | write | merchant amazon | This endpoint provides a list of sellers of the specified product on Amazon. Billed per request. |
| POST | v3/merchant/amazon/sellers/live/html | write | merchant amazon | This endpoint provides results in the HTML format. Billed per request. |
| GET | v3/merchant/amazon/sellers/task_get/advanced/{id} | read | merchant amazon | Get the results of a Merchant Amazon sellers task (advanced). |
| GET | v3/merchant/amazon/sellers/task_get/html/{id} | read | merchant amazon | Get the results of a Merchant Amazon sellers task (html). |
| POST | v3/merchant/amazon/sellers/task_post | write | merchant amazon | Create Merchant Amazon sellers tasks. Billed per task. |
| GET | v3/merchant/amazon/sellers/tasks_ready | read | merchant amazon | List completed Merchant Amazon sellers tasks whose results are ready. |
| GET | v3/merchant/google/languages | read | merchant google | List the languages Merchant Google supports. |
| GET | v3/merchant/google/locations | read | merchant google | List the locations Merchant Google supports. |
| GET | v3/merchant/google/locations/{id} | read | merchant google | List the locations Merchant Google supports. |
| GET | v3/merchant/google/product_info/task_get/advanced/{id} | read | merchant google | Get the results of a Merchant Google product info task (advanced). |
| POST | v3/merchant/google/product_info/task_post | write | merchant google | Create Merchant Google product info tasks. Billed per task. |
| GET | v3/merchant/google/product_info/tasks_ready | read | merchant google | List completed Merchant Google product info tasks whose results are ready. |
| GET | v3/merchant/google/products/task_get/advanced/{id} | read | merchant google | Get the results of a Merchant Google products task (advanced). |
| GET | v3/merchant/google/products/task_get/html/{id} | read | merchant google | Get the results of a Merchant Google products task (html). |
| POST | v3/merchant/google/products/task_post | write | merchant google | Create Merchant Google products tasks. Billed per task. |
| GET | v3/merchant/google/products/tasks_ready | read | merchant google | List completed Merchant Google products tasks whose results are ready. |
| GET | v3/merchant/google/sellers/ad_url/{id} | write | merchant google | Resolve a Google Shopping ad URL. Kept out of read: billed per request. |
| GET | v3/merchant/google/sellers/task_get/advanced/{id} | read | merchant google | Get the results of a Merchant Google sellers task (advanced). |
| POST | v3/merchant/google/sellers/task_post | write | merchant google | Create Merchant Google sellers tasks. Billed per task. |
| GET | v3/merchant/google/sellers/tasks_ready | read | merchant google | List completed Merchant Google sellers tasks whose results are ready. |
| GET | v3/on_page/available_filters | read | on-page | List the filters On-Page endpoints accept. |
| POST | v3/on_page/content_parsing | read | on-page | This endpoint allows parsing the content on any page you specify and will return the structured content of the target page, including link URLs, anchors, headings, and textual content. |
| POST | v3/on_page/content_parsing/live | write | on-page | This endpoint allows parsing the content on any page you specify and will return the structured content of the target page, including link URLs, anchors, headings, and textual content. Billed per request. |
| POST | v3/on_page/duplicate_content | read | on-page | This endpoint returns a list of pages that have content similar to the page specified in the request. |
| POST | v3/on_page/duplicate_tags | read | on-page | This endpoint returns a list of pages that contain duplicate title or description tags. |
| POST | v3/on_page/errors | read | on-page | List On-Page tasks that returned errors. |
| POST | v3/on_page/force_stop | write | on-page | This endpoint is designed to force stop the crawl process of websites you specified in a task. |
| POST | v3/on_page/id_list | read | on-page | List On-Page task IDs created in a time range. |
| POST | v3/on_page/instant_pages | write | on-page | Using this function you will get page-specific data with detailed information on how well a particular page is optimized for organic search. Billed per result. |
| POST | v3/on_page/keyword_density | read | on-page | This endpoint will provide you with keyword density and keyword frequency data for terms appearing on the specified website or web page. |
| GET | v3/on_page/lighthouse/audits | read | on-page | The OnPage Lighthouse API is based on Google’s open-source Lighthouse project and provides data on the quality of web pages. |
| GET | v3/on_page/lighthouse/languages | read | on-page | List the languages On-Page lighthouse supports. |
| POST | v3/on_page/lighthouse/live/json | write | on-page | The OnPage Lighthouse API is based on Google’s open-source Lighthouse project for measuring the quality of web pages and web apps. Billed per request. |
| GET | v3/on_page/lighthouse/task_get/json/{id} | read | on-page | Get the results of an On-Page lighthouse task (json). |
| POST | v3/on_page/lighthouse/task_post | write | on-page | Create On-Page lighthouse tasks. Billed per task. |
| GET | v3/on_page/lighthouse/tasks_ready | read | on-page | List completed On-Page lighthouse tasks whose results are ready. |
| GET | v3/on_page/lighthouse/versions | read | on-page | OnPage Lighthouse API is based on Google’s open-source Lighthouse project and provides data on the quality of web pages. |
| POST | v3/on_page/links | read | on-page | This endpoint will provide you with a list of internal and external links detected on a target website. |
| POST | v3/on_page/microdata | read | on-page | This endpoint is designed to validate structured JSON-LD data and Microdata. |
| POST | v3/on_page/non_indexable | read | on-page | This endpoint returns a list of pages that are blocked from being indexed by Google and other search engines through robots.txt, HTTP headers, or meta tags settings. |
| POST | v3/on_page/page_screenshot | write | on-page | Using this endpoint, you can capture a full high-quality screenshot of any webpage. Billed per result. |
| POST | v3/on_page/pages | read | on-page | This endpoint returns a list of crawled pages with on-page check-ups and other metrics related to the page performance. |
| POST | v3/on_page/pages_by_resource | read | on-page | This endpoint will return the list of pages where a specific resource is located. |
| POST | v3/on_page/raw_html | read | on-page | This endpoint returns the HTML of a page you indicate in the request. |
| POST | v3/on_page/redirect_chains | read | on-page | Redirect chains occur when there are at least two redirects between the initial URL and the destination URL. |
| POST | v3/on_page/resources | read | on-page | This endpoint will provide you with a list of resources, including images, scripts, stylesheets, and broken elements. |
| GET | v3/on_page/summary/{id} | read | on-page | Using this function, you can get the overall information on a website as well as drill down into exact on-page issues of a website that has been scanned. |
| POST | v3/on_page/task_post | write | on-page | Create On-Page tasks. Billed per task. |
| GET | v3/on_page/tasks_ready | read | on-page | List completed On-Page tasks whose results are ready. |
| POST | v3/on_page/uncrawlable_resources | read | on-page | This endpoint returns a list of resources detected on the target website that could not be crawled due to a content type inconsistency. |
| POST | v3/on_page/waterfall | read | on-page | This endpoint is designed to provide you with the page speed insights. |
| POST | v3/serp/ai_summary | write | serp | The purpose of the Live SERP API AI Summary endpoint is to provide a summary of the content found on any SERP and generate a response based on the user’s specified prompt. Billed per result. |
| POST | v3/serp/errors | read | serp | List SERP tasks that returned errors. |
| POST | v3/serp/id_list | read | serp | List SERP task IDs created in a time range. |
| POST | v3/serp/screenshot | write | serp | Using the Live Page Screenshot endpoint, you can capture a screenshot of any SERP page. Billed per result. |
| GET | v3/serp/tasks_ready | read | serp | List completed SERP tasks whose results are ready. |
| GET | v3/serp/baidu/languages | read | serp baidu | List the languages SERP Baidu supports. |
| GET | v3/serp/baidu/locations | read | serp baidu | List the locations SERP Baidu supports. |
| GET | v3/serp/baidu/locations/{id} | read | serp baidu | List the locations SERP Baidu supports. |
| GET | v3/serp/baidu/organic/task_get/advanced/{id} | read | serp baidu | Get the results of a SERP Baidu organic task (advanced). |
| GET | v3/serp/baidu/organic/task_get/html/{id} | read | serp baidu | Get the results of a SERP Baidu organic task (html). |
| GET | v3/serp/baidu/organic/task_get/regular/{id} | read | serp baidu | Get the results of a SERP Baidu organic task (regular). |
| POST | v3/serp/baidu/organic/task_post | write | serp baidu | Create SERP Baidu organic tasks. Billed per task. |
| GET | v3/serp/baidu/organic/tasks_fixed | read | serp baidu | List SERP Baidu organic tasks whose results were recently fixed. |
| GET | v3/serp/baidu/organic/tasks_ready | read | serp baidu | List completed SERP Baidu organic tasks whose results are ready. |
| GET | v3/serp/bing/languages | read | serp bing | List the languages SERP Bing supports. |
| GET | v3/serp/bing/locations | read | serp bing | List the locations SERP Bing supports. |
| GET | v3/serp/bing/locations/{id} | read | serp bing | List the locations SERP Bing supports. |
| POST | v3/serp/bing/organic/live/advanced | write | serp bing | Live SERP provides real-time data on top 100 search engine results for the specified keyword, search engine, and location. Billed per request. |
| POST | v3/serp/bing/organic/live/html | write | serp bing | Live SERP HTML provides a raw HTML page of search engine results for the specified keyword, search engine, and location. Billed per request. |
| POST | v3/serp/bing/organic/live/regular | write | serp bing | Live SERP provides real-time data on search engine results for the specified keyword, search engine, and location. Billed per request. |
| GET | v3/serp/bing/organic/task_get/advanced/{id} | read | serp bing | Get the results of a SERP Bing organic task (advanced). |
| GET | v3/serp/bing/organic/task_get/html/{id} | read | serp bing | Get the results of a SERP Bing organic task (html). |
| GET | v3/serp/bing/organic/task_get/regular/{id} | read | serp bing | Get the results of a SERP Bing organic task (regular). |
| POST | v3/serp/bing/organic/task_post | write | serp bing | Create SERP Bing organic tasks. Billed per task. |
| GET | v3/serp/bing/organic/tasks_fixed | read | serp bing | List SERP Bing organic tasks whose results were recently fixed. |
| GET | v3/serp/bing/organic/tasks_ready | read | serp bing | List completed SERP Bing organic tasks whose results are ready. |
| GET | v3/serp/google/ads_advertisers/locations | read | serp google | List the locations SERP Google ads advertisers supports. |
| GET | v3/serp/google/ads_advertisers/task_get/advanced/{id} | read | serp google | Get the results of a SERP Google ads advertisers task (advanced). |
| POST | v3/serp/google/ads_advertisers/task_post | write | serp google | Create SERP Google ads advertisers tasks. Billed per task. |
| GET | v3/serp/google/ads_advertisers/tasks_ready | read | serp google | List completed SERP Google ads advertisers tasks whose results are ready. |
| GET | v3/serp/google/ads_search/locations | read | serp google | List the locations SERP Google ads search supports. |
| GET | v3/serp/google/ads_search/task_get/advanced/{id} | read | serp google | Get the results of a SERP Google ads search task (advanced). |
| POST | v3/serp/google/ads_search/task_post | write | serp google | Create SERP Google ads search tasks. Billed per task. |
| GET | v3/serp/google/ads_search/tasks_ready | read | serp google | List completed SERP Google ads search tasks whose results are ready. |
| GET | v3/serp/google/ai_mode/languages | read | serp google | List the languages SERP Google ai mode supports. |
| POST | v3/serp/google/ai_mode/live/advanced | write | serp google | Google AI Mode SERP API provides search results from the AI Mode feature of Google Search. Billed per request. |
| POST | v3/serp/google/ai_mode/live/html | write | serp google | Live SERP HTML provides a raw HTML page of a Google AI Mode search result for the specified keyword and location. Billed per request. |
| GET | v3/serp/google/ai_mode/task_get/advanced/{id} | read | serp google | Get the results of a SERP Google ai mode task (advanced). |
| GET | v3/serp/google/ai_mode/task_get/html/{id} | read | serp google | Get the results of a SERP Google ai mode task (html). |
| POST | v3/serp/google/ai_mode/task_post | write | serp google | Create SERP Google ai mode tasks. Billed per task. |
| GET | v3/serp/google/ai_mode/tasks_fixed | read | serp google | List SERP Google ai mode tasks whose results were recently fixed. |
| GET | v3/serp/google/ai_mode/tasks_ready | read | serp google | List completed SERP Google ai mode tasks whose results are ready. |
| POST | v3/serp/google/autocomplete/live/advanced | write | serp google | Google Autocomplete is a feature within Google Search that improves the search experience by allowing users to complete searches they started to type. Billed per request. |
| GET | v3/serp/google/autocomplete/task_get/advanced/{id} | read | serp google | Get the results of a SERP Google autocomplete task (advanced). |
| POST | v3/serp/google/autocomplete/task_post | write | serp google | Create SERP Google autocomplete tasks. Billed per task. |
| GET | v3/serp/google/autocomplete/tasks_fixed | read | serp google | List SERP Google autocomplete tasks whose results were recently fixed. |
| GET | v3/serp/google/autocomplete/tasks_ready | read | serp google | List completed SERP Google autocomplete tasks whose results are ready. |
| POST | v3/serp/google/dataset_info/live/advanced | write | serp google | Live Google Dataset Info provides real-time data on the dataset you specify in the request. Billed per request. |
| GET | v3/serp/google/dataset_info/task_get/advanced/{id} | read | serp google | Get the results of a SERP Google dataset info task (advanced). |
| POST | v3/serp/google/dataset_info/task_post | write | serp google | Create SERP Google dataset info tasks. Billed per task. |
| GET | v3/serp/google/dataset_info/tasks_fixed | read | serp google | List SERP Google dataset info tasks whose results were recently fixed. |
| GET | v3/serp/google/dataset_info/tasks_ready | read | serp google | List completed SERP Google dataset info tasks whose results are ready. |
| POST | v3/serp/google/dataset_search/live/advanced | write | serp google | Live Google Dataset Search provides real-time data on the top 20 Google Dataset search engine results. Billed per request. |
| GET | v3/serp/google/dataset_search/task_get/advanced/{id} | read | serp google | Get the results of a SERP Google dataset search task (advanced). |
| POST | v3/serp/google/dataset_search/task_post | write | serp google | Create SERP Google dataset search tasks. Billed per task. |
| GET | v3/serp/google/dataset_search/tasks_fixed | read | serp google | List SERP Google dataset search tasks whose results were recently fixed. |
| GET | v3/serp/google/dataset_search/tasks_ready | read | serp google | List completed SERP Google dataset search tasks whose results are ready. |
| POST | v3/serp/google/finance_explore/live/advanced | write | serp google | Live Google Finance Explore provides real-time data from the ‘Explore’ tab of Google Finance. Billed per request. |
| POST | v3/serp/google/finance_explore/live/html | write | serp google | Live SERP HTML provides raw HTML page from the ‘Explore’ tab of Google Finance. Billed per request. |
| GET | v3/serp/google/finance_explore/task_get/advanced/{id} | read | serp google | Get the results of a SERP Google finance explore task (advanced). |
| GET | v3/serp/google/finance_explore/task_get/html/{id} | read | serp google | Get the results of a SERP Google finance explore task (html). |
| POST | v3/serp/google/finance_explore/task_post | write | serp google | Create SERP Google finance explore tasks. Billed per task. |
| GET | v3/serp/google/finance_explore/tasks_ready | read | serp google | List completed SERP Google finance explore tasks whose results are ready. |
| POST | v3/serp/google/finance_markets/live/advanced | write | serp google | Live Google Finance Markets provides real-time data from the ‘Markets’ tab of Google Finance. Billed per request. |
| POST | v3/serp/google/finance_markets/live/html | write | serp google | Live SERP HTML provides raw HTML from the ‘Markets’ tab of Google Finance. Billed per request. |
| GET | v3/serp/google/finance_markets/task_get/advanced/{id} | read | serp google | Get the results of a SERP Google finance markets task (advanced). |
| GET | v3/serp/google/finance_markets/task_get/html/{id} | read | serp google | Get the results of a SERP Google finance markets task (html). |
| POST | v3/serp/google/finance_markets/task_post | write | serp google | Create SERP Google finance markets tasks. Billed per task. |
| GET | v3/serp/google/finance_markets/tasks_ready | read | serp google | List completed SERP Google finance markets tasks whose results are ready. |
| POST | v3/serp/google/finance_quote/live/advanced | write | serp google | Live Google Finance Quote provides real-time data from the ‘Quote’ tab of Google Finance. Billed per request. |
| POST | v3/serp/google/finance_quote/live/html | write | serp google | Live SERP HTML provides raw HTML from the ‘Quote’ tab of Google Finance. Billed per request. |
| GET | v3/serp/google/finance_quote/task_get/advanced/{id} | read | serp google | Get the results of a SERP Google finance quote task (advanced). |
| GET | v3/serp/google/finance_quote/task_get/html/{id} | read | serp google | Get the results of a SERP Google finance quote task (html). |
| POST | v3/serp/google/finance_quote/task_post | write | serp google | Create SERP Google finance quote tasks. Billed per task. |
| GET | v3/serp/google/finance_quote/tasks_ready | read | serp google | List completed SERP Google finance quote tasks whose results are ready. |
| POST | v3/serp/google/finance_ticker_search/live/advanced | write | serp google | Live Google Finance Ticker Search allows you to search for financial instruments available on Google Finance along with additional information. Billed per request. |
| GET | v3/serp/google/finance_ticker_search/task_get/advanced/{id} | read | serp google | Get the results of a SERP Google finance ticker search task (advanced). |
| POST | v3/serp/google/finance_ticker_search/task_post | write | serp google | Create SERP Google finance ticker search tasks. Billed per task. |
| GET | v3/serp/google/finance_ticker_search/tasks_ready | read | serp google | List completed SERP Google finance ticker search tasks whose results are ready. |
| POST | v3/serp/google/images/live/advanced | write | serp google | Live Google Images SERP provides real-time data on top 100 images results for the specified keyword, search engine, and location. Billed per request. |
| POST | v3/serp/google/images/live/html | write | serp google | Live SERP HTML provides a raw HTML page of 100 search engine results for the specified keyword, search engine, and location. Billed per request. |
| GET | v3/serp/google/images/task_get/advanced/{id} | read | serp google | Get the results of a SERP Google images task (advanced). |
| GET | v3/serp/google/images/task_get/html/{id} | read | serp google | Get the results of a SERP Google images task (html). |
| POST | v3/serp/google/images/task_post | write | serp google | Create SERP Google images tasks. Billed per task. |
| GET | v3/serp/google/images/tasks_fixed | read | serp google | List SERP Google images tasks whose results were recently fixed. |
| GET | v3/serp/google/images/tasks_ready | read | serp google | List completed SERP Google images tasks whose results are ready. |
| GET | v3/serp/google/jobs/task_get/advanced/{id} | read | serp google | Get the results of a SERP Google jobs task (advanced). |
| GET | v3/serp/google/jobs/task_get/html/{id} | read | serp google | Get the results of a SERP Google jobs task (html). |
| POST | v3/serp/google/jobs/task_post | write | serp google | Create SERP Google jobs tasks. Billed per task. |
| GET | v3/serp/google/jobs/tasks_fixed | read | serp google | List SERP Google jobs tasks whose results were recently fixed. |
| GET | v3/serp/google/jobs/tasks_ready | read | serp google | List completed SERP Google jobs tasks whose results are ready. |
| GET | v3/serp/google/languages | read | serp google | List the languages SERP Google supports. |
| POST | v3/serp/google/local_finder/live/advanced | write | serp google | Live Google Local_finder SERP provides real-time search engine results for the specified keyword and location. Billed per request. |
| POST | v3/serp/google/local_finder/live/html | write | serp google | Live Google Local Finder SERP HTML provides a raw HTML page of the search engine results for the specified keyword, search engine, and location. Billed per request. |
| GET | v3/serp/google/local_finder/task_get/advanced/{id} | read | serp google | Get the results of a SERP Google local finder task (advanced). |
| GET | v3/serp/google/local_finder/task_get/html/{id} | read | serp google | Get the results of a SERP Google local finder task (html). |
| POST | v3/serp/google/local_finder/task_post | write | serp google | Create SERP Google local finder tasks. Billed per task. |
| GET | v3/serp/google/local_finder/tasks_fixed | read | serp google | List SERP Google local finder tasks whose results were recently fixed. |
| GET | v3/serp/google/local_finder/tasks_ready | read | serp google | List completed SERP Google local finder tasks whose results are ready. |
| GET | v3/serp/google/locations | read | serp google | List the locations SERP Google supports. |
| GET | v3/serp/google/locations/{id} | read | serp google | List the locations SERP Google supports. |
| POST | v3/serp/google/maps/live/advanced | write | serp google | Live Google Maps SERP provides real-time data on top 100 search engine results for the specified keyword, search engine, and location. Billed per request. |
| GET | v3/serp/google/maps/task_get/advanced/{id} | read | serp google | Get the results of a SERP Google maps task (advanced). |
| POST | v3/serp/google/maps/task_post | write | serp google | Create SERP Google maps tasks. Billed per task. |
| GET | v3/serp/google/maps/tasks_fixed | read | serp google | List SERP Google maps tasks whose results were recently fixed. |
| GET | v3/serp/google/maps/tasks_ready | read | serp google | List completed SERP Google maps tasks whose results are ready. |
| POST | v3/serp/google/news/live/advanced | write | serp google | Live Google News SERP provides real-time data on top search engine results for the specified keyword, search engine, and location. Billed per request. |
| POST | v3/serp/google/news/live/html | write | serp google | Live SERP HTML provides a raw HTML page of 10 search engine results for the specified keyword, search engine, and location. Billed per request. |
| GET | v3/serp/google/news/task_get/advanced/{id} | read | serp google | Get the results of a SERP Google news task (advanced). |
| GET | v3/serp/google/news/task_get/html/{id} | read | serp google | Get the results of a SERP Google news task (html). |
| POST | v3/serp/google/news/task_post | write | serp google | Create SERP Google news tasks. Billed per task. |
| GET | v3/serp/google/news/tasks_fixed | read | serp google | List SERP Google news tasks whose results were recently fixed. |
| GET | v3/serp/google/news/tasks_ready | read | serp google | List completed SERP Google news tasks whose results are ready. |
| POST | v3/serp/google/organic/live/advanced | write | serp google | Live SERP provides real-time data on top search engine results for the specified keyword, search engine, and location. Billed per request. |
| POST | v3/serp/google/organic/live/html | write | serp google | Live SERP HTML provides a raw HTML page of search engine results for the specified keyword, search engine, and location. Billed per request. |
| POST | v3/serp/google/organic/live/regular | write | serp google | Live SERP provides real-time data on search engine results for the specified keyword, search engine, and location. Billed per request. |
| GET | v3/serp/google/organic/task_get/advanced/{id} | read | serp google | Get the results of a SERP Google organic task (advanced). |
| GET | v3/serp/google/organic/task_get/html/{id} | read | serp google | Get the results of a SERP Google organic task (html). |
| GET | v3/serp/google/organic/task_get/regular/{id} | read | serp google | Get the results of a SERP Google organic task (regular). |
| POST | v3/serp/google/organic/task_post | write | serp google | Create SERP Google organic tasks. Billed per task. |
| GET | v3/serp/google/organic/tasks_fixed | read | serp google | List SERP Google organic tasks whose results were recently fixed. |
| GET | v3/serp/google/organic/tasks_ready | read | serp google | List completed SERP Google organic tasks whose results are ready. |
| GET | v3/serp/google/search_by_image/task_get/advanced/{id} | read | serp google | Get the results of a SERP Google search by image task (advanced). |
| POST | v3/serp/google/search_by_image/task_post | write | serp google | Create SERP Google search by image tasks. Billed per task. |
| GET | v3/serp/google/search_by_image/tasks_fixed | read | serp google | List SERP Google search by image tasks whose results were recently fixed. |
| GET | v3/serp/google/search_by_image/tasks_ready | read | serp google | List completed SERP Google search by image tasks whose results are ready. |
| GET | v3/serp/naver/organic/task_get/advanced/{id} | read | serp naver | Get the results of a SERP Naver organic task (advanced). |
| GET | v3/serp/naver/organic/task_get/html/{id} | read | serp naver | Get the results of a SERP Naver organic task (html). |
| GET | v3/serp/naver/organic/task_get/regular/{id} | read | serp naver | Get the results of a SERP Naver organic task (regular). |
| POST | v3/serp/naver/organic/task_post | write | serp naver | Create SERP Naver organic tasks. Billed per task. |
| GET | v3/serp/naver/organic/tasks_fixed | read | serp naver | List SERP Naver organic tasks whose results were recently fixed. |
| GET | v3/serp/naver/organic/tasks_ready | read | serp naver | List completed SERP Naver organic tasks whose results are ready. |
| GET | v3/serp/seznam/languages | read | serp seznam | List the languages SERP Seznam supports. |
| GET | v3/serp/seznam/locations | read | serp seznam | List the locations SERP Seznam supports. |
| GET | v3/serp/seznam/locations/{id} | read | serp seznam | List the locations SERP Seznam supports. |
| GET | v3/serp/seznam/organic/task_get/advanced/{id} | read | serp seznam | Get the results of a SERP Seznam organic task (advanced). |
| GET | v3/serp/seznam/organic/task_get/html/{id} | read | serp seznam | Get the results of a SERP Seznam organic task (html). |
| GET | v3/serp/seznam/organic/task_get/regular/{id} | read | serp seznam | Get the results of a SERP Seznam organic task (regular). |
| POST | v3/serp/seznam/organic/task_post | write | serp seznam | Create SERP Seznam organic tasks. Billed per task. |
| GET | v3/serp/seznam/organic/tasks_fixed | read | serp seznam | List SERP Seznam organic tasks whose results were recently fixed. |
| GET | v3/serp/seznam/organic/tasks_ready | read | serp seznam | List completed SERP Seznam organic tasks whose results are ready. |
| GET | v3/serp/yahoo/languages | read | serp yahoo | List the languages SERP Yahoo supports. |
| GET | v3/serp/yahoo/locations | read | serp yahoo | List the locations SERP Yahoo supports. |
| GET | v3/serp/yahoo/locations/{id} | read | serp yahoo | List the locations SERP Yahoo supports. |
| POST | v3/serp/yahoo/organic/live/advanced | write | serp yahoo | Live SERP provides real-time data on top search engine results. Billed per request. |
| POST | v3/serp/yahoo/organic/live/html | write | serp yahoo | Live SERP HTML provides a raw HTML page of search engine results for the specified keyword, search engine, and location. Billed per request. |
| POST | v3/serp/yahoo/organic/live/regular | write | serp yahoo | Live Yahoo SERP provides real-time data on search engine results for the specified keyword, search engine, and location. Billed per request. |
| GET | v3/serp/yahoo/organic/task_get/advanced/{id} | read | serp yahoo | Get the results of a SERP Yahoo organic task (advanced). |
| GET | v3/serp/yahoo/organic/task_get/html/{id} | read | serp yahoo | Get the results of a SERP Yahoo organic task (html). |
| GET | v3/serp/yahoo/organic/task_get/regular/{id} | read | serp yahoo | Get the results of a SERP Yahoo organic task (regular). |
| POST | v3/serp/yahoo/organic/task_post | write | serp yahoo | Create SERP Yahoo organic tasks. Billed per task. |
| GET | v3/serp/yahoo/organic/tasks_fixed | read | serp yahoo | List SERP Yahoo organic tasks whose results were recently fixed. |
| GET | v3/serp/yahoo/organic/tasks_ready | read | serp yahoo | List completed SERP Yahoo organic tasks whose results are ready. |
| GET | v3/serp/youtube/languages | read | serp youtube | List the languages SERP YouTube supports. |
| GET | v3/serp/youtube/locations | read | serp youtube | List the locations SERP YouTube supports. |
| GET | v3/serp/youtube/locations/{id} | read | serp youtube | List the locations SERP YouTube supports. |
| POST | v3/serp/youtube/organic/live/advanced | write | serp youtube | Live SERP provides real-time data on the top 20 blocks of YouTube search engine results. Billed per request. |
| GET | v3/serp/youtube/organic/task_get/advanced/{id} | read | serp youtube | Get the results of a SERP YouTube organic task (advanced). |
| POST | v3/serp/youtube/organic/task_post | write | serp youtube | Create SERP YouTube organic tasks. Billed per task. |
| GET | v3/serp/youtube/organic/tasks_ready | read | serp youtube | List completed SERP YouTube organic tasks whose results are ready. |
| POST | v3/serp/youtube/video_comments/live/advanced | write | serp youtube | Live YouTube Comments provides real-time data on comments on the video you specify in the request. Billed per request. |
| GET | v3/serp/youtube/video_comments/task_get/advanced/{id} | read | serp youtube | Get the results of a SERP YouTube video comments task (advanced). |
| POST | v3/serp/youtube/video_comments/task_post | write | serp youtube | Create SERP YouTube video comments tasks. Billed per task. |
| GET | v3/serp/youtube/video_comments/tasks_fixed | read | serp youtube | List SERP YouTube video comments tasks whose results were recently fixed. |
| GET | v3/serp/youtube/video_comments/tasks_ready | read | serp youtube | List completed SERP YouTube video comments tasks whose results are ready. |
| POST | v3/serp/youtube/video_info/live/advanced | write | serp youtube | Live YouTube Video Info provides real-time data on the video you specify in the request. Billed per request. |
| GET | v3/serp/youtube/video_info/task_get/advanced/{id} | read | serp youtube | Get the results of a SERP YouTube video info task (advanced). |
| POST | v3/serp/youtube/video_info/task_post | write | serp youtube | Create SERP YouTube video info tasks. Billed per task. |
| GET | v3/serp/youtube/video_info/tasks_fixed | read | serp youtube | List SERP YouTube video info tasks whose results were recently fixed. |
| GET | v3/serp/youtube/video_info/tasks_ready | read | serp youtube | List completed SERP YouTube video info tasks whose results are ready. |
| POST | v3/serp/youtube/video_subtitles/live/advanced | write | serp youtube | Live YouTube Subtitles provides real-time data on subtitles in the video you specify in the request. Billed per request. |
| GET | v3/serp/youtube/video_subtitles/task_get/advanced/{id} | read | serp youtube | Get the results of a SERP YouTube video subtitles task (advanced). |
| POST | v3/serp/youtube/video_subtitles/task_post | write | serp youtube | Create SERP YouTube video subtitles tasks. Billed per task. |
| GET | v3/serp/youtube/video_subtitles/tasks_fixed | read | serp youtube | List SERP YouTube video subtitles tasks whose results were recently fixed. |
| GET | v3/serp/youtube/video_subtitles/tasks_ready | read | serp youtube | List completed SERP YouTube video subtitles tasks whose results are ready. |
