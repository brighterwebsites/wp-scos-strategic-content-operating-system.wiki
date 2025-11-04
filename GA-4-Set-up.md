### Content Strategy Tracking

Your GA4 tracking automatically includes these custom dimensions on every page view:

* content_topic - The topic entered in the Topic field
* content_intent - The intent (e.g., Informational, Commercial, Transactional)
* content_purpose - The purpose (e.g., Pillar, Supporting, Service Page)
* optimization_status - The optimization status (e.g., CRO Testing, Optimised 90+)
* pillar_page - The pillar page title (as entered in field)

These dimensions are sent with all page views and events, allowing you to segment and analyze content performance in GA4.

## GA4 Setup Instructions

Go to GA4 Admin ? Data display ? Custom definitions
Create custom dimensions for: 
* content_intent, 
* content_purpose, 
* content_topic, 
* optimization_status, 
* pillar_page
Set all dimensions to "Event scope" with matching event parameter names
Wait 24-48 hours for data to populate
Use these dimensions in your GA4 reports and explorations