(()=>{
  const last = performance.getEntriesByType('resource').slice(-5).map(e=>e.name).join('\n');
  console.log('recent requests:\n'+last);
})();




/rest/scriptrunner/latest/custom/tempoWorkType?issueKey=DM-50238&callback=cb
