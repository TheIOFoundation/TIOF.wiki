@startuml
scale 1024 width
scale 768 height

!define osaPuml https://raw.githubusercontent.com/Crashedmind/PlantUML-opensecurityarchitecture2-icons/master
!include osaPuml/Common.puml
!include osaPuml/User/all.puml
!include osaPuml/Hardware/all.puml
!include osaPuml/Misc/all.puml
!include osaPuml/Server/all.puml
!include osaPuml/Site/all.puml


!Add:
! Slack Apps + Bots
! Google Docs Addons
! WP Plugins

'------------------------------------------------
' Infrastructure Funnels
together {
osa_desktop(GSuite, "GSuite", "SAAS", "Google")
osa_desktop(GSuiteAdmin, "GSuite Admin", "SAAS", "Google")
osa_laptop(Salesforce, "Salesforce", "SAAS", "Salesforce")
osa_iPhone(Github, "Github", "SAAS", "Microsoft")
osa_iPhone(Slack, "Slack", "SAAS", "Salesforce")
osa_iPhone(Basaas, "Basaas", "SAAS", "Basaas")
osa_server(n8n, "n8n", "Hosted", "n8n.io")
osa_desktop(Bl.ink, "Bl.ink", "SAAS", "Bl.ink")
osa_desktop(Wordpress, "Wordpress", "SAAS", "Automattic")
osa_desktop(Canva, "Canva", "SAAS", "Canva")
osa_desktop(Figma, "Figma", "SAAS", "Figma")
osa_desktop(GoogleMail, "GMail", "SAAS", "Google")  
osa_desktop(GoogleCalendar, "Google Calendar", "SAAS", "Google")
osa_desktop(GoogleDrive, "Google Drive", "SAAS", "Google")
osa_desktop(GoogleDocs, "Google Docs", "SAAS", "Google")
osa_desktop(GoogleSheets, "Google Sheets", "SAAS", "Google")
osa_desktop(GoogleSlides, "Google Slides", "SAAS", "Google")
osa_desktop(GoogleForms, "Google Forms", "SAAS", "Google")
osa_desktop(GoogleKeep, "Google Keep", "SAAS", "Google")
osa_desktop(GoogleJamboard, "Google Jamboard", "SAAS", "Google")
osa_desktop(OVIO, "OVIO", "SAAS", "OVIO")
osa_desktop(Airmeet, "Airmeet", "SAAS", "Airmeet")
osa_desktop(BetterUptime, "BetterUptime", "SAAS", "BetterUptime")
osa_desktop(Calendar.com, "Calendar.com", "SAAS", "Calendar.com")
osa_desktop(Encharge.io, "Encharge.io", "SAAS", "Encharge.io")
osa_desktop(Qpage, "Qpage", "SAAS", "Qpage")
osa_desktop(QpageOrg, "EoI Page", "SAAS", "Qpage")
osa_desktop(TypeBot, "Bot Platform", "SAAS", "TypeBot")
osa_desktop(RADAAR, "RADAAR", "SAAS", "RADAAR")
osa_desktop(Overlay, "Overlay", "SAAS", "Overlay")
osa_desktop(CovveScan, "Covve Scan", "SAAS", "Covve")
osa_desktop(DocDown, "DocDown", "SAAS", "DocDown")
osa_desktop(Hexowatch, "Hexowatch", "SAAS", "Hexact")
osa_desktop(Hexomate, "Hexomate", "SAAS", "Hexact")
osa_desktop(Signaturely, "Signaturely", "SAAS", "Signaturely")
osa_desktop(EasyClout, "EasyClout", "SAAS", "EasyClout")
osa_desktop(Postoplan, "Postoplan", "SAAS", "Postoplan")
osa_desktop(WP301Redirects, "WP 301 Redirects", "SAAS", "XXX")
osa_desktop(Postaga, "Postaga", "SAAS", "Postaga")
osa_desktop(Eventee, "Eventee", "SAAS", "Eventee")
osa_desktop(Fleeq, "Fleeq", "SAAS", "Fleeq")
osa_desktop(Invideo, "Invideo", "SAAS", "Invideo")
osa_desktop(Stoplight.io, "Stoplight.io", "SAAS", "Stoplight.io(?)")
osa_desktop(Postman, "Postman", "SAAS", "Postman(?)")
osa_desktop(BrowserStack, "BrowserStack", "SAAS", "BrowserStack(?)")
osa_desktop(StackEdit, "StackEdit", "SAAS", "StackEdit(?)")
osa_desktop(GitBook, "GitBook", "SAAS", "GitBook(?)")
osa_desktop(HackMD.io, "HackMD.io", "SAAS", "HackMD.io(?)")
osa_desktop(Matomo, "Matomo", "SAAS", "Matomo(?)")
osa_desktop(SonarCloud, "Sonar Cloud", "SAAS", "Sonar Cloud (?)")
osa_desktop(APITemplate.io, "APITemplate.io", "SAAS", "APITemplate.io (?)")

' Channels
osa_desktop(LinkedIn, "LinkedIn", "SAAS", "Microsoft")
osa_desktop(Twitter, "Twitter", "SAAS", "Twitter")
osa_desktop(Telegram, "Telegram", "SAAS", "Telegram")
osa_desktop(Facebook, "Facebook", "SAAS", "Facebook")
osa_desktop(Instagram, "Instagram", "SAAS", "Facebook")
osa_desktop(Start.me, "Start.me", "SAAS", "Start.me")
osa_desktop(RSS, "RSS", "SAAS", "Wordpres(?)")
osa_desktop(Eventbrite, "Eventbrite", "SAAS", "Eventbrite")
osa_desktop(Meetup, "Meetup", "SAAS", "Meetup")
osa_desktop(Gitcoin, "Gitcoin", "SAAS", "Gitcoin")



' Finance
osa_desktop(Stripe, "Stripe", "SAAS", "Stripe")
osa_desktop(Wise, "Wise", "SAAS", "Wise")
osa_desktop(UOB, "UOB", "SAAS", "UOB")
osa_desktop(Coinbase, "Coinbase", "SAAS", "Coinbase")
osa_desktop(GithubSponsors, "Github Sponsors", "SAAS", "Microsoft")
osa_desktop(DonorBox, "DonorBox", "SAAS", "DonorBox")
osa_desktop(BuyMeACoffee, "Buy Me A Coffee", "SAAS", "BuyMeACoffee(?)")
  
osa_desktop(hotjar, "hotjar", "SAAS", "hotjar")
osa_desktop(Cloudflare, "Cloudflare", "SAAS", "Cloudflare")
osa_desktop(Azure, "Azure", "SAAS", "Microsoft")
osa_desktop(AWS, "AWS", "SAAS", "Amazon")
osa_desktop(WebHosting, "Web Hosting", "SAAS", "Kualo")
osa_desktop(DomainNameProvider1, "Domain Name Provider", "SAAS", "Namecheap")
osa_desktop(DomainNameProvider1, "Domain Name Provider", "SAAS", "Kualo")



  

osa_desktop(GlobalDataEntry, "Global Data Entry", "SAAS", "Google")
osa_desktop(PlanUMLLibrary, "PlanUML Library", "SAAS", "GitHub(?)")
}

GSuiteAdmin --> GSuite: TIOF Members manual management
GSuite --> Salesforce: TIOF Members sync
Salesforce --> GSuite: TIOF Members sync
Salesforce --> Airmeet: TIOF Members, Audience, OSS Projects, Organizations sync
Salesforce --> PlanUMLLibrary: Update TIOF's PlanUML library
GSuite --> Slack: TIOF Members sync
GSuite --> Github: TIOF Members sync
GSuite --> Basaas: TIOF Members sync
GSuite --> hotjar: TIOF Members sync
GSuite --> GoogleCalendar: TIOF Calendar assigment
GSuite --> Azure: TIOF Members sync
GoogleDrive --> Github: Sync Files
Github --> GoogleDrive: Sync Files
Encharge.io --> Salesforce: Contacts & Segments sync
Salesforce --> Encharge.io: Contacts & Segments sync
Qpage --> Salesforce: TIOF Members sync
QpageOrg--> Qpage : EoI Submission
GlobalDataEntry --> Salesforce: Leads sync
DomainNameProvider1 --> Cloudflare: Transfer NS Servers + Config
DomainNameProvider2 --> Cloudflare: Transfer NS Servers + Config
WebHosting--> Wordpress: Hosting


'------------------------------------------------
'GH as project core
together {
osa_desktop(OPERATIONS, "", "OPERATIONS", "OPERATIONS")
osa_desktop(REPOSITORY, "", "Repository", "1 Source of Truth")
osa_desktop(EDITORS, "", "EDITORS", "EDITORS")
osa_desktop(VIEWERS, "", "VIEWERS", "VIEWERS")
}
OPERATIONS --> REPOSITORY: Tasks sync
REPOSITORY--> OPERATIONS : Tasks sync
EDITORS --> REPOSITORY: Edit Repository data
REPOSITORY--> VIEWERS: View Repository information


'------------------------------------------------
'Leads Lifecycle
together {
osa_desktop(LeadsSources, "", "Lead Sources", "Several")
osa_desktop(LeadsNotReady, "", "Salesforce", "Salesforce")
osa_desktop(LeadsCleanUp, "", "Salesforce", "Salesforce")
osa_desktop(LeadsReady, "", "Salesforce", "Salesforce")
osa_desktop(LeadsUse, "", "APPS", "Several")
}
LeadsSources--> LeadsNotReady: Sync Leads In
LeadsNotReady --> LeadsCleanUp: Clean up Leads
LeadsCleanUp --> LeadsReady: Set Leads as Ready
LeadsReady--> LeadsUse: Sync Leads Out




'------------------------------------------------
' Updates & Reporting Lifecycle
together {
osa_desktop(UpdateSources, "", "UpdateFunnels", "Several")
osa_desktop(UpdateReports, "", "Update Reports", "Per Project")
osa_desktop(UpdateConsolidated, "", "Update Consolidated", "Whole ORG")
osa_desktop(Channels, "", "Channels", "Several")
}
UpdateSources --> UpdateReports: Sync Leads In
UpdateReports --> UpdateConsolidated: Clean up Leads
UpdateReports --> Channels: Set Leads as Ready
UpdateConsolidated --> Channels: Sync Leads Out




'GENERIC TEMPLATES
osa_desktop(SAAS, "", "SAAS", "")
osa_desktop(Hosted, "", "Hosted", "")


footer %filename() rendered with PlantUML version %version()\nThe Hitchhiker’s Guide to PlantUML
@enduml