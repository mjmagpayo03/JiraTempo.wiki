Banner Script:
<!-- ===================== 1) Static banner ===================== -->
<font color="#00008f">
  <b>
    <ul>
      <!-- <li>Confluence Application will have a quick maintenance schedule:
           <font color="#FF0000"> Tuesday 02nd of April 2024 18:00 PM HKT to 19:00 PM HKT </font>
           Please save all work 30 Minutes before the change window to avoid any loss of data.</li> -->
      <!-- <li>Please disregard the red banner above. Paid license is already being applied on the system and should be gone within the day</li> -->
      <li>If you encounter any issues related to Jira and Confluence please raise an incident ticket on our
        <a href="https://pm.axa-asia.com/servicedesk/customer/portal/2">Service Desk</a></li>
      <!-- <li>Tempo Charging for August - December 2024:
           <a href="https://pm.axa-asia.com/browse/DM-44547">AMS BAU</a> and
           <a href="https://pm.axa-asia.com/browse/DM-44548">AMS Administrative</a></li> -->
    </ul>
  </b>
</font>

<style>
  #announcement-banner { background-color:#9fd9b4; }
</style>

<!-- ===== PROD legacy banner behaviors (safely wrapped) ===== -->
<script type="text/javascript">
(function(){
  const $ = (window.AJS && AJS.$) ? AJS.$ : (window.jQuery || window.$);
  if (!$) return;

  function removeIssueType(){
    try{
      const HIDE = new Set([
        "Onboard Entity User","Onboard Platform User","Defect","Feedback",
        "Epic","Story","Task","Bug"
      ]);
      $(".aui-list-item-link").filter(function(){
        return HIDE.has($(this).text().trim());
      }).parent().hide();
    }catch(e){}
  }

  function removeUnwantedIssueTypes(){
    try{
      $("span.drop-menu").off("click.removeIssueType").on("click.removeIssueType", removeIssueType);
      $("#issuetype-field")
        .off(".removeIssueType")
        .on("keyup.removeIssueType", removeIssueType)
        .on("click.removeIssueType", () => setTimeout(removeIssueType,1));
      $("#project").off("change.removeIssueType").on("change.removeIssueType", () => {
        setTimeout(() => {
          if (typeof window.findIssueType === "function") { window.findIssueType(); }
          else { removeIssueType(); }
        }, 1000);
      });
    }catch(e){}
  }

  function overwriteNewDemandNames(){
    try{
      const url = String(window.location.href);
      if (url.includes("&demandnew=true")){
        removeUnwantedIssueTypes();
      }
      if (url.includes("&demandcustomized=true")){
        const hdr = $(".aui-page-header-inner").get(0);
        if (hdr && hdr.innerHTML) { hdr.innerHTML = hdr.innerHTML.replace("Create Issue","Create Demand"); }
        $('label[for="issuetype-field"]').text("Demand Type");
        $('label[for="issue-create-issue-type"]').text("Demand Type");
        $('label[for="project-field"]').parent().hide();
        $('label[for="issue-create-project-name"]').parent().hide();
      } else if (url.includes("CreateIssue.jspa")){
        const $projRow = $('label[for="issue-create-project-name"]').parent();
        const projectName = $projRow.children().eq(1).text();
        if (projectName === "Demand Management" || projectName === "Demand Management UAT"){
          const $typeRow = $('label[for="issue-create-issue-type"]').parent();
          const issueType = $typeRow.children().eq(2).text();
          if (issueType === "Service Delivery Demand" || issueType === "Solution Delivery Demand"){
            const hdr = $(".aui-page-header-inner").get(0);
            if (hdr && hdr.innerHTML) { hdr.innerHTML = hdr.innerHTML.replace("Create Issue","Create Demand"); }
            $projRow.hide();
            $('label[for="issue-create-issue-type"]').text("Demand Type");
          }
        }
      }
    }catch(e){}
  }

  function addCSSRule(sheet, selector, rules, index){
    try{
      if (!sheet) return;
      if ("insertRule" in sheet) { sheet.insertRule(`${selector}{${rules}}`, index); }
      else if ("addRule" in sheet) { sheet.addRule(selector, rules, index); }
    }catch(e){}
  }

  function hidePriority(){
    try{
      const p = window.location.pathname || "";
      const qs = window.location.search || "";
      const match = p.includes("RapidBoard.jspa") &&
        (/projectKey=(DM|DMUAT|DMSTAGE|KDMSTAGE|KDM|KDMUAT)(&|$)/.test(qs));
      if (match){
        const sheet = (document.styleSheets && document.styleSheets[0]) || null;
        addCSSRule(sheet, ".ghx-priority", "display: none;", (sheet?.cssRules?.length || 0));
      }
    }catch(e){}
  }

  function replaceTAT(){
    try{
      if (window.JIRA && JIRA.ViewIssueTabs){
        JIRA.ViewIssueTabs.onTabReady(function(){
          const ttsSLA = $("#tts-sla-panel_heading");
          if (ttsSLA.length && !(ttsSLA.html() || "").includes("TAT Panel")){
            ttsSLA.find(".toggle-title").last().text("TAT Panel");
            ttsSLA.append("<style>.tts-sla-box__sla-prefix{visibility:hidden}.tts-sla-box__sla-prefix:before{content:'TAT';visibility:visible;position:absolute}</style>");
          }
        });
      }
    }catch(e){}
  }

  replaceTAT();
  $(window).on("load", function(){
    overwriteNewDemandNames();
    hidePriority();
  });
})();
</script>

<!-- ===================== 2) Tempo Work Attribute Helper — v6.5 ===================== -->
<script>
(() => {
  /* ============================================================
   * Tempo Work Attribute Helper — v6.5
   * - Task dropdown (custom, JSONP)
   * - Hide native Task row (Grid + List)
   * - Warn for missing Activity Code (parent issues only)
   * - Disable submit when warning is visible OR no Task selected
   * - Inject {_Task_: "<choice>"} only for create/update payloads
   * ============================================================ */

  /* ---------- Config ---------- */
  const ATTR_KEY         = "_Task_";             // PROD attribute key
  const NATIVE_LABEL     = "Task";               // native field label
  const CUSTOM_LABEL     = "Task";               // shown label (no “from API”)
  const JSONP_ENDPOINT   = "/rest/scriptrunner/latest/custom/tempoWorkType";
  const AC_FIELD         = "customfield_17447";  // Activity Code field
  const EXEMPT_ISSUES    = new Set([
    // Add demand keys here to suppress the AC warning entirely
    "DM-50267","DM-50238"
  ]);
  const EXEMPT_TYPES     = new Set(["Sub-task","Sub-task (technical)","Change Request"]);
  const KTAXA_GROUP_NAME = "DM-KTAXA";

  const OBSERVE_DEBOUNCE_MS = 120;

  /* ---------- State ---------- */
  const S = {
    ktaxa: null,
    lastIssueKey: null,
    lastSeenIssueKey: null,
    lastOptionsKey: null,
    selection: "",
    fetching: new Map(),
    acCache: new Map(),
    typeCache: new Map(),
    wiredXHR: false,
    wiredFetch: false,
    bodyMO: null,
    formMO: null,
    formMOStarted: false,
    debounceTimer: null
  };

  const log  = (...a) => console.log("%c[WorkAttr]", "color:#2aa", ...a);
  const warn = (...a) => console.warn("%c[WorkAttr]", "color:#d80", ...a);

  /* ---------- CSS ---------- */
  function onceStyle() {
    if (document.getElementById("workattr-style")) return;
    const css = `
      .workattr-hide-native{ display:none !important; }
      .custom-workattr-host{ margin:8px 0 8px; }
      .custom-workattr-label{ font-weight:600; display:block; margin-bottom:6px; }
      .custom-workattr-select{ width:100%; height:40px; }
      .custom-workattr-warning{ color:#c00; font-size:.85rem; margin-top:6px; }
      .workattr-disabled-btn{ pointer-events:none !important; opacity:.6 !important; }
    `;
    const el = document.createElement("style");
    el.id = "workattr-style";
    el.textContent = css;
    document.head.appendChild(el);
  }

  /* ---------- Basics ---------- */
  const RX_KEY = /\b[A-Z][A-Z0-9]+-\d+\b/;
  const isDM   = k => /^DM-\d+$/i.test(k || "");

  function getForm() { return document.querySelector("#worklogForm"); }

  async function isKTAXA() {
    if (S.ktaxa !== null) return S.ktaxa;
    try {
      const r = await fetch("/rest/api/2/myself?expand=groups");
      if (!r.ok) throw 0;
      const me = await r.json();
      const names = (me?.groups?.items || []).map(g => (g?.name || "").toUpperCase());
      S.ktaxa = names.includes(KTAXA_GROUP_NAME.toUpperCase());
    } catch { S.ktaxa = false; }
    return S.ktaxa;
  }

  function extractIssueKeyFromDOM(form) {
    if (!form) return null;
    for (const a of form.querySelectorAll('a[href*="/browse/"]')) {
      const m = (a.getAttribute('href') || '').match(RX_KEY);
      if (m) return m[0].toUpperCase();
    }
    for (const el of form.querySelectorAll('[data-issue-key],[data-issueKey],[data-testid*="issue"],[data-test-id*="issue"]')) {
      const bag = [
        el.getAttribute('data-issue-key') || '',
        el.getAttribute('data-issueKey')  || '',
        el.getAttribute('data-testid')    || '',
        el.getAttribute('data-test-id')   || '',
        el.textContent || ''
      ].join(' ');
      const m = bag.match(RX_KEY);
      if (m) return m[0].toUpperCase();
    }
    const desc = form.querySelector('#comment, textarea[id*="comment"]');
    if (desc) {
      const m = (desc.value || '').match(RX_KEY);
      if (m) return m[0].toUpperCase();
    }
    const m = (form.textContent || '').match(RX_KEY);
    return m ? m[0].toUpperCase() : null;
  }

  function sniffIssueKeyFromURL(url) {
    if (!url) return;
    let key = null;
    const mQ = url.match(/[?&]issueKey=([^&#]+)/i);
    if (mQ) key = decodeURIComponent(mQ[1]);
    else {
      const m1 = url.match(/\/issue\/([A-Z][A-Z0-9]+-\d+)/i);
      key = (m1 && m1[1]) || (url.match(RX_KEY) || [])[0] || null;
    }
    if (key) {
      key = key.toUpperCase();
      if (S.lastSeenIssueKey !== key) {
        S.lastSeenIssueKey = key;
        if (getForm()) setTimeout(loadForCurrentForm, 0);
      }
    }
  }

  /* ---------- DOM task row helpers ---------- */
  function findNativeTaskRow(form) {
    if (!form) return null;
    let lab = form.querySelector(`label[for="${ATTR_KEY}"]`);
    if (!lab) lab = [...form.querySelectorAll("label")]
      .find(l => (l.textContent || "").trim().toLowerCase() === NATIVE_LABEL.toLowerCase());
    if (!lab) return null;
    // Tempo renders different wrappers across views. Use a tolerant container selector.
    return lab.closest('[role="group"], .aui-field, .sc-bKhNmF') || lab.parentElement?.parentElement || lab.parentElement;
  }

  function hideNativeTaskRows(form){
    const host = form.querySelector('#custom-workattr-host');
    if (!host) return;

    const ROW_SEL = '[role="group"], .aui-field, .sc-bKhNmF';
    const hostRow = host.closest(ROW_SEL) || host;
    const rows = new Set();

    // Any label that says "Task", but not inside our host
    form.querySelectorAll('label').forEach(lab => {
      const txt = (lab.textContent || '').trim().toLowerCase();
      if (txt !== NATIVE_LABEL.toLowerCase()) return;
      if (lab.closest('#custom-workattr-host')) return;
      const r = lab.closest(ROW_SEL) || lab.parentElement;
      if (r && r !== hostRow) rows.add(r);
    });

    // Generic native select/comboboxes that might be the Tempo Task
    const ctrlSel = [
      `[id="${ATTR_KEY}"]`,
      `[name="${ATTR_KEY}"]`,
      `[aria-label="${NATIVE_LABEL}"]`,
      '[data-test-id*="work-attribute"] select',
      '[data-test-id*="work-attribute"] [role="combobox"]'
    ].join(',');

    form.querySelectorAll(ctrlSel).forEach(ctrl => {
      if (ctrl.closest('#custom-workattr-host')) return;
      const r = ctrl.closest(ROW_SEL) || ctrl.parentElement;
      if (r && r !== hostRow) rows.add(r);
    });

    rows.forEach(r => r.classList.add('workattr-hide-native'));
  }

  function ensureCustomHost(form) {
    if (!form) return null;
    let host = form.querySelector("#custom-workattr-host");
    if (host) return host;

    // Insert our host right after the native Task row (so layout stays stable)
    const nativeRow = findNativeTaskRow(form);
    const insertAfter = nativeRow || form.querySelector('[role="group"], .aui-field, .sc-bKhNmF');
    if (!insertAfter) return null;

    host = document.createElement("div");
    host.id = "custom-workattr-host";
    host.className = "custom-workattr-host";
    host.innerHTML = `
      <label class="custom-workattr-label" for="custom-workattr-select">${CUSTOM_LABEL}</label>
      <select id="custom-workattr-select" class="custom-workattr-select">
        <option value="">Select an option...</option>
      </select>
      <div id="custom-workattr-warning" class="custom-workattr-warning" style="display:none;">
        Log Time is disabled since Activity Code is not yet available. Please select your Domain BAU demand to log it temporarily to BAU.
      </div>
    `;

    if (insertAfter?.parentElement) {
      insertAfter.parentElement.insertBefore(host, insertAfter.nextSibling);
    } else {
      form.appendChild(host);
    }

    // Hide the native Task row (aggressively, List & Grid view)
    hideNativeTaskRows(form);
    setTimeout(() => hideNativeTaskRows(form), 0);
    setTimeout(() => hideNativeTaskRows(form), 250);

    return host;
  }

  function getCustomSelect(form){ return form?.querySelector("#custom-workattr-select") || null; }
  function getWarnBox(form){ return form?.querySelector("#custom-workattr-warning") || null; }

  function getSubmitBtn(form) {
    // Limit to the dialog form; do not touch the main toolbar “Log Time” button
    return form?.querySelector('[name="submitWorklogButton"]')
        || [...(form?.querySelectorAll('button') || [])]
           .find(b => /^(log time|update)$/i.test((b.textContent || '').trim()));
  }

  function fillSelect(select, options, preselect) {
    const keep = new Set();
    select.innerHTML = `<option value="">Select an option...</option>`;
    for (const opt of options) {
      if (!opt || !opt.value) continue;
      if (keep.has(opt.value)) continue;
      keep.add(opt.value);
      const o = document.createElement("option");
      o.value = opt.value;
      o.textContent = opt.value;
      select.appendChild(o);
    }
    if (preselect && keep.has(preselect)) select.value = preselect;
  }

  /* ---------- Data ---------- */
  function jsonp(url) {
    return new Promise((resolve, reject) => {
      const cb = "tempoWorkAttrCB_" + Math.random().toString(36).slice(2);
      const sep = url.includes("?") ? "&" : "?";
      const src = `${url}${sep}callback=${cb}`;
      const s = document.createElement("script");
      let done = false;

      window[cb] = (data) => { if (done) return; done = true; cleanup(); resolve(data); };
      function cleanup(){ try{delete window[cb]}catch{} s.remove(); }
      s.onerror = () => { if (done) return; done = true; cleanup(); reject(new Error("JSONP failed")); };
      s.src = src;
      document.body.appendChild(s);
    });
  }

  async function fetchOptionsFor(issueKey) {
    if (!issueKey) return [];
    if (S.fetching.has(issueKey)) return S.fetching.get(issueKey);
    const p = (async () => {
      const url = `${JSONP_ENDPOINT}?issueKey=${encodeURIComponent(issueKey)}`;
      const data = await jsonp(url).catch(() => ({}));
      const list = Array.isArray(data?.values) ? data.values : [];
      return list.map(v => ({ key: v.key, value: v.value }));
    })();
    S.fetching.set(issueKey, p);
    return p;
  }

  async function getIssueMeta(issueKey) {
    if (!issueKey) return { isParent:true, hasAC:true };
    if (S.typeCache.has(issueKey) && S.acCache.has(issueKey)) {
      return { isParent: S.typeCache.get(issueKey), hasAC: S.acCache.get(issueKey) };
    }
    try {
      const r = await fetch(`/rest/api/2/issue/${encodeURIComponent(issueKey)}?fields=${AC_FIELD},issuetype,parent`);
      if (!r.ok) throw 0;
      const j = await r.json();
      const typeName = (j?.fields?.issuetype?.name || "").trim();
      const hasParent = !!j?.fields?.parent;
      const isParent = !(hasParent || EXEMPT_TYPES.has(typeName));
      const acVal = j?.fields?.[AC_FIELD];
      const hasAC = !!(acVal && String(acVal).trim().length > 0);
      S.typeCache.set(issueKey, isParent);
      S.acCache.set(issueKey, hasAC);
      return { isParent, hasAC };
    } catch {
      // Fail-open
      S.typeCache.set(issueKey, true);
      S.acCache.set(issueKey, true);
      return { isParent:true, hasAC:true };
    }
  }

  /* ---------- Gate (warning + disable) ---------- */
  async function applyGate(form) {
    if (!form) return;

    // KTAXA: native controls only (no warning, no disable)
    if (await isKTAXA()) {
      const row = findNativeTaskRow(form);
      if (row) row.classList.remove("workattr-hide-native");
      form.querySelector("#custom-workattr-host")?.remove();
      const warnBox = getWarnBox(form);
      if (warnBox) warnBox.style.display = "none";
      const btn = getSubmitBtn(form); if (btn) { btn.disabled = false; btn.classList.remove("workattr-disabled-btn"); }
      return;
    }

    const key = S.lastIssueKey;
    const select = getCustomSelect(form);
    const warnBox = getWarnBox(form);
    const hasTask = !!(select && select.value);

    let showWarn = false;
    if (key && isDM(key) && !EXEMPT_ISSUES.has(key)) {
      const { isParent, hasAC } = await getIssueMeta(key);
      showWarn = isParent && !hasAC;
    }

    if (warnBox) warnBox.style.display = showWarn ? "block" : "none";

    // Disable submit when warning is visible OR no Task selected
    const btn = getSubmitBtn(form);
    if (btn) {
      const block = showWarn || !hasTask;
      btn.disabled = !!block;
      btn.setAttribute("data-state", block ? "not-active" : "active");
      btn.setAttribute("aria-disabled", String(!!block));
      btn.classList.toggle("workattr-disabled-btn", !!block);
    }
  }

  /* ---------- Main loader ---------- */
  async function loadForCurrentForm() {
    const form = getForm();
    if (!form) return;
    if (S.debounceTimer) clearTimeout(S.debounceTimer);

    S.debounceTimer = setTimeout(async () => {
      const issueKey = extractIssueKeyFromDOM(form) || S.lastSeenIssueKey;
      if (!issueKey) { warn("issueKey not found"); return; }

      if (S.lastIssueKey !== issueKey) {
        S.lastIssueKey = issueKey;
        S.selection = "";
      }

      if (await isKTAXA()) {
        const row = findNativeTaskRow(form);
        if (row) row.classList.remove("workattr-hide-native");
        form.querySelector("#custom-workattr-host")?.remove();
        const warnBox = getWarnBox(form);
        if (warnBox) warnBox.style.display = "none";
        const btn = getSubmitBtn(form); if (btn) { btn.disabled = false; btn.classList.remove("workattr-disabled-btn"); }
        return;
      }

      onceStyle();
      const host = ensureCustomHost(form);
      if (!host) return;

      const select = getCustomSelect(form);
      if (S.lastOptionsKey !== issueKey) {
        const options = await fetchOptionsFor(issueKey).catch(() => []);
        S.lastOptionsKey = issueKey;
        fillSelect(select, options, S.selection);
      }

      if (!select.__workattrBound) {
        select.__workattrBound = true;
        select.addEventListener("change", () => {
          S.selection = select.value || "";
          applyGate(form);
        });
      }

      await applyGate(form);
    }, OBSERVE_DEBOUNCE_MS);
  }

  /* ---------- Observers ---------- */
  function wireObservers() {
    if (!S.bodyMO) {
      S.bodyMO = new MutationObserver(() => {
        const form = getForm();
        if (form && !S.formMOStarted) {
          if (!S.formMO) S.formMO = new MutationObserver(() => loadForCurrentForm());
          S.formMO.observe(form, { childList: true, subtree: true, characterData: true });
          S.formMOStarted = true;
          loadForCurrentForm();
        } else if (!form && S.formMOStarted) {
          S.formMO.disconnect();
          S.formMOStarted = false;
        }
      });
      S.bodyMO.observe(document.body, { childList: true, subtree: true });
    }
    loadForCurrentForm();
  }

  /* ---------- Injection guards ---------- */
  function looksLikeCreateUpdate(bodyObj) {
    if (!bodyObj || typeof bodyObj !== "object") return false;
    if ("started" in bodyObj) return true;
    if ("timeSpentSeconds" in bodyObj) return true;
    if ("originTaskId" in bodyObj) return true;
    if ("issueId" in bodyObj) return true;
    if ("from" in bodyObj || "to" in bodyObj) return false;
    if ("offset" in bodyObj || "limit" in bodyObj) return false;
    return false;
  }

  /* ---------- Network wiring ---------- */
  function wireNetwork() {
    // XHR
    if (!S.wiredXHR) {
      S.wiredXHR = true;
      const _open = XMLHttpRequest.prototype.open;
      const _send = XMLHttpRequest.prototype.send;

      XMLHttpRequest.prototype.open = function(method, url, ...rest) {
        try { sniffIssueKeyFromURL(url); } catch {}
        this.__url = url || "";
        this.__method = (method || "").toUpperCase();
        return _open.call(this, method, url, ...rest);
      };

      XMLHttpRequest.prototype.send = function(body) {
        try {
          if (S.ktaxa === true) return _send.call(this, body);
          const isMutating = /POST|PUT/.test(this.__method || "");
          if (!isMutating || !body || typeof body !== "string") {
            return _send.call(this, body);
          }
          let obj; try { obj = JSON.parse(body); } catch { obj = null; }
          if (looksLikeCreateUpdate(obj)) {
            const form = getForm();
            const sel = form && getCustomSelect(form);
            const chosen = (sel && sel.value) || S.selection || "";
            if (chosen) {
              obj.attributes = obj.attributes || {};
              obj.attributes[ATTR_KEY] = chosen;
              body = JSON.stringify(obj);
              log("✅ Injected into XHR", { [ATTR_KEY]: chosen });
            }
          }
        } catch (e) {
          warn("XHR inject skipped due to error:", e);
        }
        return _send.call(this, body);
      };
    }

    // fetch
    if (!S.wiredFetch && window.fetch) {
      S.wiredFetch = true;
      const _fetch = window.fetch;
      window.fetch = async (input, init = {}) => {
        try {
          const url  = typeof input === "string" ? input : (input?.url || "");
          const meth = (init?.method || "GET").toUpperCase();
          sniffIssueKeyFromURL(url);

          if (S.ktaxa === true) return _fetch(input, init);

          if (/POST|PUT/.test(meth) && init?.body && typeof init.body === "string") {
            let obj; try { obj = JSON.parse(init.body); } catch { obj = null; }
            if (looksLikeCreateUpdate(obj)) {
              const form = getForm();
              const sel = form && getCustomSelect(form);
              const chosen = (sel && sel.value) || S.selection || "";
              if (chosen) {
                obj.attributes = obj.attributes || {};
                obj.attributes[ATTR_KEY] = chosen;
                init = { ...init, body: JSON.stringify(obj) };
                log("✅ Injected into fetch", { [ATTR_KEY]: chosen });
              }
            }
          }
        } catch (e) {
          warn("fetch inject skipped due to error:", e);
        }
        return _fetch(input, init);
      };
    }
  }

  /* ---------- Boot ---------- */
  function boot() {
    onceStyle();
    wireNetwork();
    wireObservers();
    log("Ready (v6.5)");
  }

  if (document.readyState === "loading") {
    document.addEventListener("DOMContentLoaded", boot);
  } else {
    boot();
  }
})();
</script>





***

***

***

***


Rest Endpoint Script:

import com.onresolve.scriptrunner.runner.rest.common.CustomEndpointDelegate
import groovy.transform.BaseScript
import groovy.json.JsonOutput
import javax.ws.rs.core.MultivaluedMap
import javax.ws.rs.core.Response

import com.atlassian.jira.component.ComponentAccessor
import com.atlassian.jira.issue.Issue

@BaseScript CustomEndpointDelegate delegate

// V4.2 — KTAXA users: always return KTAXA_OPTIONS (native dropdown only)
tempoWorkType(httpMethod: "GET") { MultivaluedMap queryParams, String body ->

    def callbackFn = (queryParams.getFirst("callback") ?: "__default").replaceAll(/[^a-zA-Z0-9_$.]/, "_")
    def issueKey = queryParams.getFirst("issueKey")?.trim()?.toUpperCase()

    def authCtx   = ComponentAccessor.getJiraAuthenticationContext()
    def currentUser = authCtx?.getLoggedInUser()
    def groupMgr  = ComponentAccessor.getGroupManager()
    boolean userInDMKTAXA = (currentUser && groupMgr?.isUserInGroup(currentUser, "DM-KTAXA"))

    // Catalogs
    def PROJECT_OPTIONS = [values: [
        [key:"PROJ", value:"REQ-Requirements Gathering and Clarification"],
        [key:"PROJ", value:"REQ-Requirements Walkthrough"],
        [key:"PROJ", value:"PLN-X0X2 Analysis and Study"],
        [key:"PROJ", value:"PLN-X0X2 Solutioning"],
        [key:"PROJ", value:"PLN-X0X2 Estimation"],
        [key:"PROJ", value:"DSN-Analysis and Study Support"],
        [key:"PROJ", value:"DSN-Functional Specification"],
        [key:"PROJ", value:"DSN-Technical Specification"],
        [key:"PROJ", value:"BLD-Coding"],
        [key:"PROJ", value:"BLD-Unit Testing"],
        [key:"PROJ", value:"TST-Planning and Preparation (NIT,SIT,PT,PnT)"],
        [key:"PROJ", value:"TST-Support and Execution (NIT,SIT,PT,PnT)"],
        [key:"PROJ", value:"TST-UAT Planning and Preparation"],
        [key:"PROJ", value:"TST-UAT Support and Execution"],
        [key:"PROJ", value:"DPL-Pre-Implementation"],
        [key:"PROJ", value:"DPL-Deployment"],
        [key:"PROJ", value:"WTY-IVT Support"],
        [key:"PROJ", value:"WTY-Warranty"],
        [key:"PROJ", value:"PJM-Project Management"],
        [key:"PROJ", value:"PJM-Issue and Risk Management"],
        [key:"PROJ", value:"PJM-Budget Monitoring & Control"],
    ]]

    // For now mirrors PROJ; feel free to change values later without touching logic
    def KTAXA_OPTIONS = [values: PROJECT_OPTIONS.values.collect { [key:"PROJ", value: it.value] }]

    def BAU_LOA_OPTIONS = [values: [
        [key:"BAU", value:"BAU-LOA-Production Support"],
        [key:"BAU", value:"BAU-LOA-Incident Management"],
        [key:"BAU", value:"BAU-LOA-Change & Deployment Management"],
        [key:"BAU", value:"BAU-LOA-Release & Environment Management"],               
        [key:"BAU", value:"BAU-LOA-Service Management"],
        [key:"BAU", value:"BAU-LOA-Problem Management"],
        [key:"BAU", value:"BAU-LOA-Executive Managementt"],
        [key:"BAU", value:"BAU-LOA-Batch Management"],
        [key:"BAU", value:"BAU-Operational Activities"],
        [key:"BAU", value:"BAU-Project Support"],
        [key:"BAU", value:"BAU-Meetings"],
        [key:"BAU", value:"BAU-People Management"],
        [key:"BAU", value:"BAU-Adhoc Activities"],
        [key:"BAU", value:"BAU-Reports & Analytics"],
        [key:"BAU", value:"BAU-Training"],
        [key:"BAU", value:"BAU-Pending Activity Code"],        
    ]]

    def ADMIN_OPTIONS = [values: [
        [key:"Admin", value:"Non-Billable Vacation or Annual Leave"],
        [key:"Admin", value:"Non-Billable Sick Leave (Short Term)"],
        [key:"Admin", value:"Non-Billable Medical Leave (Long Term)"],
        [key:"Admin", value:"Non-Billable Emergency Leave"],
        [key:"Admin", value:"Non-Billable Maternity/Paternity Leave5"],
        [key:"Admin", value:"Non-Billable Caregiver Leave"],
        [key:"Admin", value:"Non-Billable Bereavement Leave"],
        [key:"Admin", value:"Non-Billable New Joiner Activities"],
        [key:"Admin", value:"Non-Billable Leaver Activities"],
        [key:"Admin", value:"Non-Billable Business Travel"],
        [key:"Admin", value:"Non-Billable Trainings or Meetings"],
        [key:"Admin", value:"Non-Billable Ad Hoc Activities"],
        [key:"Admin", value:"Non-Billable Company or Team Events"],
        [key:"Admin", value:"Non-Billable Not Chargeable to Demands"],
    ]]

    // === New top rule: KTAXA users always get KTAXA_OPTIONS ===
    if (userInDMKTAXA) {
        def json = JsonOutput.toJson(KTAXA_OPTIONS)
        def responseText = "${callbackFn}(${json})"
        return Response.ok(responseText.toString())
            .header("Content-Type", "application/javascript")
            .header("Cache-Control", "no-store, no-cache, must-revalidate, max-age=0")
            .header("Pragma", "no-cache")
            .build()
    }

    // Existing rules
    def options
    if (issueKey in ["DM-50235","DM-50236","DM-50237","DM-50238","DM-50239","DM-50240","DM-50241","DM-47398","DM-50242","DM-50243","DM-50234","DM-50233","DM-50244","DM-50245","DM-50246","DM-47406","DM-47407","DM-47408","DM-47409","DM-47410","DM-47484","DM-47391","DM-47392","DM-47394","DM-47395","DM-47671","DM-47396","DM-47397","DM-47399","DM-47400","DM-47401","DM-47402","DM-47403","DM-47404","DM-47405"]) {
        options = BAU_LOA_OPTIONS
    } else if (issueKey == "DM-50267") {
        options = ADMIN_OPTIONS
    } else if (issueKey?.startsWith("L2L3SUPP-") || issueKey?.startsWith("PODFP-") || issueKey?.startsWith("L2L3PFIX-")) {
        options = BAU_LOA_OPTIONS
    } else {
        options = PROJECT_OPTIONS
    }

    def json = JsonOutput.toJson(options)
    def responseText = "${callbackFn}(${json})"
    return Response.ok(responseText.toString())
        .header("Content-Type", "application/javascript")
        .header("Cache-Control", "no-store, no-cache, must-revalidate, max-age=0")
        .header("Pragma", "no-cache")
        .build()
}



<img width="1915" height="932" alt="image" src="https://github.com/user-attachments/assets/17a3af41-ab57-4765-8664-166e96fd788e" />


<img width="1885" height="887" alt="image" src="https://github.com/user-attachments/assets/6076f0b0-b15b-4182-8ee2-ceacc02f1918" />


<img width="1182" height="926" alt="image" src="https://github.com/user-attachments/assets/da2a7396-f9fe-43ea-a8c6-f5ea4b22e2f4" />


