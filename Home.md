Welcome to the cloudtestbed wiki!
json_template='{"reportType" : "", "actionText" : "", "requestedBy" : "", "reason" : ""}'

echo ${json_template} | jq -c --arg reportType "${report_type}"  '.["reportType"]=$reportType'
{"reportType":"ecpPowerCycle","actionText":"","requestedBy":"","reason":""}
