<font color="#00008f">
<b>
<ul>
     <!--<li>Confluence Application will have a quick maintenance schedule:  <font color="#FF0000"> Tuesday 02nd of April 2024 18:00 PM HKT to 19:00 PM HKT </font> Please save all work 30 Minutes before the change window to avoid any loss of data.</li>-->
    <!--<li>Please disregard the red banner above. Paid license is already being applied on the system and should be gone within the day</li>-->
    <li>If you encounter any issues related to Jira and Confluence please raise an incident ticket on our <a href="https://pm.axa-asia.com/servicedesk/customer/portal/2">Service Desk</a></li>
    <!--    <li>Tempo Charging for August - December 2024: <a href="https://pm.axa-asia.com/browse/DM-44547">AMS BAU</a> and <a href="https://pm.axa-asia.com/browse/DM-44548">AMS Administrative</a> </li> -->

</ul>
</b>
</font>




<style>
#announcement-banner {
    background-color:#9fd9b4;
}
</style>
<!--Stage here-->

<script type='text/javascript'>
var removeIssueType = function() {
jQuery(".aui-list-item-link").filter(function(){
    return jQuery(this).text() === "Onboard Entity User" || jQuery(this).text() === "Onboard Platform User" || jQuery(this).text() === "Defect" || jQuery(this).text() === "Feedback" || jQuery(this).text() === "Epic" || jQuery(this).text() === "Story" || jQuery(this).text() === "Task" || jQuery(this).text() === "Bug"}
    ).parent().hide();
}
 
var removeUnwantedIssueTypes = function() {
    jQuery("span.drop-menu").click(removeIssueType);
    jQuery("#issuetype-field").keyup(removeIssueType);
    jQuery("#issuetype-field").click(function() {
        setTimeout(removeIssueType, 1);
    });
    jQuery("#project").change(function() {
        setTimeout(findIssueType, 1000);
    });
}
 
var overwriteNewDemandNames = function() {
    if (document.URL.includes('&demandnew=true')){
        removeUnwantedIssueTypes()       
    }
    if (document.URL.includes('&demandcustomized=true')){
        if (AJS.$('.aui-page-header-inner')[0].innerHTML){
            AJS.$('.aui-page-header-inner')[0].innerHTML = AJS.$('.aui-page-header-inner')[0].innerHTML.replace('Create Issue', 'Create Demand')
        }
        if (AJS.$('label[for="issuetype-field"]')){
            AJS.$('label[for="issuetype-field"]').text('Demand Type')
        }
        if (AJS.$('label[for="issue-create-issue-type"]')){
            AJS.$('label[for="issue-create-issue-type"]').text('Demand Type')
        }
        if (AJS.$('label[for="project-field"]')){
            AJS.$('label[for="project-field"]').parent().hide()
        }
        if (AJS.$('label[for="issue-create-project-name"]')){
            AJS.$('label[for="issue-create-project-name"]').parent().hide()
        }
    } else if (document.URL.includes('CreateIssue.jspa')){
        var projectName = AJS.$('label[for="issue-create-project-name"]').parent().children()[1].innerText;
        if (AJS.$('label[for="issue-create-project-name"]') && (projectName === 'Demand Management' || projectName === 'Demand Management UAT')){
            var issueType = AJS.$('label[for="issue-create-issue-type"]').parent().children()[2].innerText
            if (issueType === 'Service Delivery Demand' || issueType === 'Solution Delivery Demand'){
                if (AJS.$('.aui-page-header-inner')[0].innerHTML){
                    AJS.$('.aui-page-header-inner')[0].innerHTML = AJS.$('.aui-page-header-inner')[0].innerHTML.replace('Create Issue', 'Create Demand')
                }
                 
                AJS.$('label[for="issue-create-project-name"]').parent().hide()
 
                if (AJS.$('label[for="issue-create-issue-type"]')){
                    AJS.$('label[for="issue-create-issue-type"]').text('Demand Type')
                }
            }
        }
    }
}
 
var addCSSRule = function(sheet, selector, rules, index) {
    if("insertRule" in sheet) {
        sheet.insertRule(selector + "{" + rules + "}", index);
    }
    else if("addRule" in sheet) {
        sheet.addRule(selector, rules, index);
    }
}
 
var hidePriority = function(){
    if (window){
        var searchStr = window.location.search
        if (window.location.pathname.includes('RapidBoard.jspa') && (searchStr.match('.*projectKey=DM$') != null || searchStr.match('.*projectKey=DM&.*') != null || searchStr.match('.*projectKey=DMUAT$') != null || searchStr.match('.*projectKey=DMUAT&.*') != null || searchStr.match('.*projectKey=DMSTAGE$') != null || searchStr.match('.*projectKey=DMSTAGE&.*') != null || searchStr.match('.*projectKey=KDMSTAGE&.*') != null || searchStr.match('.*projectKey=KDM&.*') != null || searchStr.match('.*projectKey=KDMUAT&.*') != null )){
            addCSSRule(document.styleSheets[0], ".ghx-priority", "display: none;")
        }
    }
}

var replaceTAT = function(){
    if (JIRA.ViewIssueTabs){
        JIRA.ViewIssueTabs.onTabReady(function(){
            var ttsSLA = AJS.$("#tts-sla-panel_heading");
            if (ttsSLA.html() && ttsSLA.html().includes("TAT Panel") != true){
                ttsSLA.find('.toggle-title').last().text("TAT Panel");
                ttsSLA.append("<style>.tts-sla-box__sla-prefix { visibility: hidden; } .tts-sla-box__sla-prefix:before { content: 'TAT'; visibility: visible; position: absolute; }</style>")
            }
        });
    }
}


replaceTAT()

AJS.$(window).load(function(){
    overwriteNewDemandNames()
    hidePriority()
})
</script>