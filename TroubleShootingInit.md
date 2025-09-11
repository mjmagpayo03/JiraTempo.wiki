<img width="1888" height="927" alt="image" src="https://github.com/user-attachments/assets/2731a4cb-95b8-4887-90c2-4c07370b45ca" />


[WorkAttr] ▶ Fetching options for DM-41260
Tempo.jspa:474 [WorkAttr] JSONP callback (21) [{…}, {…}, {…}, {…}, {…}, {…}, {…}, {…}, {…}, {…}, {…}, {…}, {…}, {…}, {…}, {…}, {…}, {…}, {…}, {…}, {…}]
Tempo.jspa:474 [WorkAttr] gate {key: 'DM-41260', hasAC: false, exempt: false, hasTask: false, block: true}


<button class="sc-jqUVSM fHfBhB" height="default" data-state="not-active" name="submitWorklogButton" type="button"><span class="sc-kDDrLX enwQRi"><span class="sc-iqcoie eiXDSm">Log Time</span></span></button>


// 1) Issue key as parsed:
(() => extractIssueKey(document.querySelector('#worklogForm')))()

// 2) Button state dump:
(() => {
  const b = document.querySelector('#worklogForm [name="submitWorklogButton"]');
  return { outer: b?.outerHTML, disabledProp: b?.disabled };
})()

// 3) Gate snapshot:
S.lastIssueKey; S.selection;




(() => extractIssueKey(document.querySelector('#worklogForm')))()
null
(() => { const b = document.querySelector('#worklogForm [name="submitWorklogButton"]'); return { outer: b?.outerHTML, disabledProp: b?.disabled }; })()
{outer: undefined, disabledProp: undefined}
S.lastIssueKey; S.selection;
null
