Bronze bucket name = yt-data-pipeline-bronze-varun
Silver bucket name = yt-data-pipeline-silver-varun
Gold bucket name = yt-data-pipeline-gold-varun

SNS ARN = arn:aws:sns:ap-south-1:096925074024:yt-data-pipeline-alert-dev:074b9cba-097b-4892-beee-f88484cef4af

Glue Bronze: yt_pipeline_bronze_dev
Glue Silver: yt_pipeline_silver_dev
Glue Gold: yt_pipeline_gold_dev

------------------------------
Glue Jobs configuration
------------------------------

--bronze_database: yt_pipeline_bronze_dev
--bronze_table: raw_statistics
--silver_bucket: yt-data-pipeline-silver-varun
--silver_database: yt_pipeline_silver_dev
--silver_table: clean_statistics