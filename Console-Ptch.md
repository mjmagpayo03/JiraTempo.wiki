1. // See all matching buttons and whether they live inside #worklogForm
[...document.querySelectorAll('button[name="submitWorklogButton"], button')]
  .filter(b => /^(log time|update)$/i.test((b.textContent||'').trim()))
  .map((b,i) => ({
    i,
    inForm: !!b.closest('#worklogForm'),
    text: b.textContent.trim(),
    selector: b.getAttribute('name') || '(no name)'
  }));
2. // Get the dialog button (only the one inside the form)
const f   = document.querySelector('#worklogForm');
const btn = f && ([...f.querySelectorAll('button')].find(b => /^(log time|update)$/i.test((b.textContent||'').trim())) 
            || f.querySelector('button[name="submitWorklogButton"]'));

btn && {
  found: !!btn,
  disabled: btn.disabled,
  state: btn.getAttribute('data-state'),
  aria: btn.getAttribute('aria-disabled'),
  pointerEvents: getComputedStyle(btn).pointerEvents,
  className: btn.className
};
3. // Disable (should grey out + become unclickable)
(() => {
  const f=document.querySelector('#worklogForm'); 
  const b=f && ([...f.querySelectorAll('button')].find(x=>/^(log time|update)$/i.test((x.textContent||'').trim())) 
           || f.querySelector('button[name="submitWorklogButton"]'));
  if(!b) return 'dialog button NOT found';
  b.disabled = true;
  b.setAttribute('data-state','not-active');
  b.setAttribute('aria-disabled','true');
  b.classList.add('workattr-disabled-btn'); // our CSS forces pointer-events:none
  return {disabled:b.disabled, state:b.getAttribute('data-state'), aria:b.getAttribute('aria-disabled')};
})();


or

// Re-enable (for comparison)
(() => {
  const f=document.querySelector('#worklogForm'); 
  const b=f && ([...f.querySelectorAll('button')].find(x=>/^(log time|update)$/i.test((x.textContent||'').trim())) 
           || f.querySelector('button[name="submitWorklogButton"]'));
  if(!b) return 'dialog button NOT found';
  b.disabled = false;
  b.setAttribute('data-state','active');
  b.setAttribute('aria-disabled','false');
  b.classList.remove('workattr-disabled-btn');
  return {disabled:b.disabled, state:b.getAttribute('data-state'), aria:b.getAttribute('aria-disabled')};
})();

4. const sel  = document.querySelector('#worklogForm #custom-workattr-select');
const warn = document.querySelector('#worklogForm #custom-workattr-warning');
({
  taskValue: sel ? sel.value : '(no custom select)',
  warnVisible: !!(warn && getComputedStyle(warn).display !== 'none')
});
5. 
// Logs whenever disabled/data-state/class changes on the dialog button
const f=document.querySelector('#worklogForm');
const b=f && ([...f.querySelectorAll('button')]
  .find(x=>/^(log time|update)$/i.test((x.textContent||'').trim())) 
  || f.querySelector('button[name="submitWorklogButton"]'));

const mo = new MutationObserver(muts => {
  console.log('btn-change', {
    disabled: b.disabled,
    state: b.getAttribute('data-state'),
    cls: b.className
  });
});
b && mo.observe(b, {attributes:true, attributeFilter:['disabled','data-state','class','aria-disabled']});
// To stop: mo.disconnect()


6. document.querySelectorAll('#worklogForm button[name="submitWorklogButton"]').length

7. function __testBlock() {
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
