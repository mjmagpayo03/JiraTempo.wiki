1. Find the dialog
function __testBlock() {
  const f = document.querySelector('#worklogForm');
  if(!f) return 'form not found';
  const sel = f.querySelector('#custom-workattr-select');
  const warn = f.querySelector('#custom-workattr-warning');
  const hasTask = !!(sel && sel.value);
  const showWarn = !!(warn && getComputedStyle(warn).display !== 'none');
  const block = showWarn || !hasTask;

  const btn = [...f.querySelectorAll('button')]
    .find(b=>/^(log time|update)$/i.test((b.textContent||'').trim())) 
    || f.querySelector('button[name="submitWorklogButton"]');

  if(!btn) return 'button not found';

  btn.disabled = block;
  btn.setAttribute('data-state', block?'not-active':'active');
  btn.setAttribute('aria-disabled', String(block));
  btn.classList.toggle('workattr-disabled-btn', block);
  return {block, hasTask, showWarn, disabled: btn.disabled};
}
__testBlock();


2. Force disable:
(() => {
  const sel = document.querySelector('#custom-workattr-select');
  const dlg = sel && (sel.closest('[role="dialog"], .aui-dialog2, [data-testid*="dialog"], [data-test-id*="dialog"]') || document.querySelector('[role="dialog"]'));
  const btn = dlg && ([...dlg.querySelectorAll('button, [role="button"]')].find(b => /^(log time|update)$/i.test((b.textContent||'').trim())));
  if (!btn) return 'dialog button not found';
  btn.disabled = true;
  btn.setAttribute('data-state','not-active');
  btn.setAttribute('aria-disabled','true');
  btn.classList.add('workattr-disabled-btn');
  return {disabled: btn.disabled, state: btn.getAttribute('data-state')};
})();
Force enable:
(() => {
  const sel = document.querySelector('#custom-workattr-select');
  const dlg = sel && (sel.closest('[role="dialog"], .aui-dialog2, [data-testid*="dialog"], [data-test-id*="dialog"]') || document.querySelector('[role="dialog"]'));
  const btn = dlg && ([...dlg.querySelectorAll('button, [role="button"]')].find(b => /^(log time|update)$/i.test((b.textContent||'').trim())));
  if (!btn) return 'dialog button not found';
  btn.disabled = false;
  btn.setAttribute('data-state','active');
  btn.setAttribute('aria-disabled','false');
  btn.classList.remove('workattr-disabled-btn');
  return {disabled: btn.disabled, state: btn.getAttribute('data-state')};
})();
3. Apply block logic
(() => {
  const sel  = document.querySelector('#custom-workattr-select');
  const warn = document.querySelector('#custom-workattr-warning');
  if (!sel) return 'select not found';
  const dlg  = sel.closest('[role="dialog"], .aui-dialog2, [data-testid*="dialog"], [data-test-id*="dialog"]') || document.querySelector('[role="dialog"]');
  const btn  = dlg && ([...dlg.querySelectorAll('button, [role="button"]')].find(b => /^(log time|update)$/i.test((b.textContent||'').trim())));
  if (!btn) return 'dialog button not found';

  const hasTask = !!sel.value;
  const showWarn = !!(warn && getComputedStyle(warn).display !== 'none');
  const block = showWarn || !hasTask;

  btn.disabled = block;
  btn.setAttribute('data-state', block ? 'not-active' : 'active');
  btn.setAttribute('aria-disabled', String(block));
  btn.classList.toggle('workattr-disabled-btn', block);

  return {block, hasTask, showWarn, disabled: btn.disabled, text: btn.textContent.trim()};
})();
