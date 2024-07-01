Welcome to the auto-testing wiki!
# unapck:
`python miniapp_data/utils/unpack_unveil_pipeline.py`

# preprocessing:
`python miniapp_data/utils/preprocess_pipeline.py`

check how many of them share the wxpay template:

`python miniapp_data/utils/check_wxpay.py`

output:

`miniapp_data/utils/check_wxpay_list.log`

check how many of them include query in their project.config.json/project.private.config.json/

`miniapp_data/utils/check_query.py`

output:

`miniapp_data/utils/tmp.log`

remove empty logs and decode the log
`python miniapp_data/utils/check_logs/rm_empty_log.py`