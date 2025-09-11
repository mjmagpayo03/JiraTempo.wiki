<img width="1305" height="837" alt="image" src="https://github.com/user-attachments/assets/5a7d00a3-a506-4e6a-b4fe-2c8f3760a4d9" />
Take a look at the screenshot attached.
Focus on DM-41281 (One with 'TEST') description and another one with 'Working on issue DM-41281').

If I edit the DM-41281 with 'TEST' Description, the Task shows Project Tasks + the BAU preselected value Screenshot:

<img width="747" height="762" alt="image" src="https://github.com/user-attachments/assets/71135ca9-93fe-4ee7-9471-bca654906b18" />

While if I edit the other worklog for DM-41281 with description: 'Working on issue DM-41281') I can see the right tasks:
Screenshot:
<img width="420" height="912" alt="image" src="https://github.com/user-attachments/assets/37b3567b-ec88-4c10-b6ce-638219cc64ef" />



(() => {
  const form = document.querySelector('#worklogForm');
  return {
    found: (form && (form.textContent.match(/\b[A-Z][A-Z0-9]+-\d+\b/g) || [])),
    extract: (form ? (function RX(){const r=/\b[A-Z][A-Z0-9]+-\d+\b/;for(const a of form.querySelectorAll('a[href*="/browse/"]')){const m=(a.getAttribute('href')||'').match(r);if(m)return m[0]}for(const el of form.querySelectorAll('[data-issue-key],[data-issueKey],[data-testid*="issue"],[data-test-id*="issue"]')){const bag=[el.getAttribute('data-issue-key')||'',el.getAttribute('data-issueKey')||'',el.getAttribute('data-testid')||'',el.getAttribute('data-test-id')||'',el.textContent||''].join(' ');const m=bag.match(r);if(m)return m[0]}for(const el of form.querySelectorAll('button,[role="button"],[class*="issue"],[id*="issue"]')){const m=(el.textContent||'').match(r);if(m)return m[0]}const d=form.querySelector('#comment, textarea[id*="comment"]');if(d){const m=(d.value||'').match(r);if(m)return m[0]}const m=(form.textContent||'').match(r);return m?m[0]:null})():null)
  };
})()
