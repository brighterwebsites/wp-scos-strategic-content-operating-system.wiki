### Content Strategy Tracking

Your GA4 tracking automatically includes these custom dimensions on every page view:

* content_topic - The topic entered in the Topic field
* content_intent - The intent (e.g., Informational, Commercial, Transactional)
* content_purpose - The purpose (e.g., Pillar, Supporting, Service Page)
* optimization_status - The optimization status (e.g., CRO Testing, Optimised 90+)
* pillar_page - The pillar page title (as entered in field)

These dimensions are sent with all page views and events, allowing you to segment and analyze content performance in GA4.

## GA4 Setup Instructions

1. Go to GA4 Admin ? Data display ? Custom definitions
2. 1. Create custom dimensions for: 
1. 1. * content_intent, 
1. 1. * content_purpose, 
1. 1. * content_topic, 
1. 1. * optimization_status, 
1. 1. * pillar_page

3. Set all dimensions to "Event scope" with matching event parameter names
4. Wait 24-48 hours for data to populate
5. Use these dimensions in your GA4 reports and explorations