Welcome to the cloudtestbed wiki!
json_template='{"reportType" : "", "actionText" : "", "requestedBy" : "", "reason" : ""}'
[[https://github.com/hqzhang/cloudtestbed/blob/master/images/cloud.jpeg|alt=octocat]]
echo ${json_template} | jq -c --arg reportType "${report_type}"  '.["reportType"]=$reportType'
{"reportType":"ecpPowerCycle","actionText":"","requestedBy":"","reason":""}

[[https://github.com/hqzhang/cloudtestbed/blob/master/images/Tree.png|alt=octocat]]