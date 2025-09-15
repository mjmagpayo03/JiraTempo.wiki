1. Find the dialog
(() => {
  // Start from our custom select, climb to the dialog container, then find the primary button
  const sel  = document.querySelector('#custom-workattr-select');
  if (!sel) return 'select not found';
  const dlg  = sel.closest('[role="dialog"], .aui-dialog2, [data-testid*="dialog"], [data-test-id*="dialog"]') || document.querySelector('[role="dialog"]');
  if (!dlg) return 'dialog root not found';

  const btn = [...dlg.querySelectorAll('button, [role="button"]')]
    .find(b => /^(log time|update)$/i.test((b.textContent || '').trim()));

  if (!btn) return 'dialog button not found';
  btn.style.outline = '3px solid #f90'; // visually confirm target
  return {
    found: true,
    text: btn.textContent.trim(),
    inForm: !!btn.closest('#worklogForm'),
    hasName: btn.hasAttribute('name'),
    nameAttr: btn.getAttribute('name') || null,
    state: btn.getAttribute('data-state'),
    disabled: btn.disabled
  };
})();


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
