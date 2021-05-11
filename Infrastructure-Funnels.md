<a id="top"></a>
![logo](http://TIOF.Click/TIOFWikiHeader)





## 20 Google Calendar >> Slack
- When a meeting is rescheduled send notification to corresponding Slack Team channel or to involved users.
Issues: #
Status: Manual / Automatic


## 30 MEC >> Google Calendar
- Create events as per sessions
- Add all attendees & Speakers & Organizations


## 40.1 Github >> Reporting Channels
- Central report (> Issues) (Weekly / Quarterly / Yearly)
- Update Crowdfunding channels
- Update Community channels

## 40.2 Gitghub >> Github
- Action: Convert folder-based wiki pages to Repo Wiki
https://github.com/marketplace?query=wiki

- Action: Convert PlanUML diagrams
https://github.com/marketplace/actions/render-plantuml-to-wiki
https://github.com/marketplace/actions/generate-plantuml

- Action: Auto generate Quickbar based on settings file



## 50 LinkedIn >> Salesforce
- Consolidate LinkedIn followers + connections to Salesforce

## 51 Email >> Salesforce
- Consolidate leads to Salesforce

## 51 Global Data Entry >> Salesforce

## 52 Encharge.io >> Salesforce


## 60 Salesforce >> Encharge.io


## 70.1 QPage >> Github
- Publish on Github the Jobs defined in QPage


## 70.2 QPage >> Salesforce
- Consolidate candidates to Salesforce


## 80 Calendar.com >> Google Calendar
- When slot is booked, ensure settings are as per SOP (Name, Meeting link, Time zone)






# PlanUML
@startuml
!define osaPuml https://raw.githubusercontent.com/Crashedmind/PlantUML-opensecurityarchitecture2-icons/master
!include osaPuml/Common.puml
!include osaPuml/User/all.puml
!include osaPuml/Hardware/all.puml
!include osaPuml/Misc/all.puml
!include osaPuml/Server/all.puml
!include osaPuml/Site/all.puml

' Devices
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


osa_desktop(DonorBox, "DonorBox", "SAAS", "DonorBox")
osa_desktop(BuyMeACoffee, "Buy Me A Coffee", "SAAS", "BuyMeACoffee(?)")

' Finance
osa_desktop(Stripe, "Stripe", "SAAS", "Stripe")
osa_desktop(Wise, "Wise", "SAAS", "Wise")
osa_desktop(UOB, "UOB", "SAAS", "UOB")
osa_desktop(Coinbase, "Coinbase", "SAAS", "Coinbase")
osa_desktop(GithubSponsors, "Github Sponsors", "SAAS", "Microsoft")

  
osa_desktop(hotjar, "hotjar", "SAAS", "hotjar")

osa_desktop(Cloudflare, "Cloudflare", "SAAS", "Cloudflare")
osa_desktop(Azure, "Azure", "SAAS", "Microsoft")
osa_desktop(AWS, "AWS", "SAAS", "Amazon")
osa_desktop(WebHosting, "Web Hosting", "SAAS", "Kualo")

osa_desktop(DomainNameProvider1, "Domain Name Provider", "SAAS", "Namecheap")
osa_desktop(DomainNameProvider1, "Domain Name Provider", "SAAS", "Kualo")


osa_desktop(SAAS, "", "SAAS", "")
osa_desktop(Hosted, "", "Hosted", "")
  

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





footer %filename() rendered with PlantUML version %version()\nThe Hitchhiker’s Guide to PlantUML
@enduml