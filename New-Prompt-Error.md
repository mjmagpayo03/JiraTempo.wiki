(()=>{
  const last = performance.getEntriesByType('resource').slice(-5).map(e=>e.name).join('\n');
  console.log('recent requests:\n'+last);
})();
Result:
(()=>{ const last = performance.getEntriesByType('resource').slice(-5).map(e=>e.name).join('\n'); console.log('recent requests:\n'+last); })();
VM80806:1 recent requests:
https://pm.axa-asia.com/rest/api/2/mypermissions?issueKey=DM-50238
https://pm.axa-asia.com/rest/api/2/myself?expand=groups
https://pm.axa-asia.com/rest/scriptrunner/latest/custom/tempoWorkType?issueKey=DM-50238&callback=tempoWorkAttrCB_n2uqu1fos2
https://pm.axa-asia.com/rest/tempo-timesheets/4/worklogs/695312/
https://pm.axa-asia.com/rest/tempo-core/1/analytics/track
undefined


/rest/scriptrunner/latest/custom/tempoWorkType?issueKey=DM-50238&callback=cb


cb({"values":[{"key":"BAU","value":"BAU-LOA-Production Support"},{"key":"BAU","value":"BAU-LOA-Incident Management"},{"key":"BAU","value":"BAU-LOA-Change & Deployment Management"},{"key":"BAU","value":"BAU-LOA-Release & Environment Management"},{"key":"BAU","value":"BAU-LOA-Service Management"},{"key":"BAU","value":"BAU-LOA-Problem Management"},{"key":"BAU","value":"BAU-LOA-Executive Managementt"},{"key":"BAU","value":"BAU-LOA-Batch Management"},{"key":"BAU","value":"BAU-Operational Activities"},{"key":"BAU","value":"BAU-Project Support"},{"key":"BAU","value":"BAU-Meetings"},{"key":"BAU","value":"BAU-People Management"},{"key":"BAU","value":"BAU-Adhoc Activities"},{"key":"BAU","value":"BAU-Reports & Analytics"},{"key":"BAU","value":"BAU-Training"},{"key":"BAU","value":"BAU-Pending Activity Code"}]})
