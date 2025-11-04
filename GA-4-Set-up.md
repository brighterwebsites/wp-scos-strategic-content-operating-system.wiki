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

Here’s exactly what you’d register in **GA4 → Admin → Custom Definitions → Custom Dimensions** so that all the `gtag('event', …, payload)` data becomes usable in your reports and explorations.

---

## **🧩 1\. Custom Dimensions (Event Scope)**

| Name | Event Parameter | Scope | Description |
| :---- | :---- | :---- | :---- |
| **Region ID** | `region_id` | Event | Tracks your internal “zone” or region source (e.g. `zone4-remote`). |
| **Content Intent** | `content_intent` | Event | High-level purpose of the content (e.g. “educate”, “convert”, “inform”). |
| **Content Purpose** | `content_purpose` | Event | The marketing purpose (e.g. “SEO Pillar”, “Case Study”, “Lead Magnet”). |
| **Content Topic** | `content_topic` | Event | Topical classification used in your ALTC structure. |
| **Optimisation Status** | `optimization_status` | Event | Shows whether the content is optimised or pending review. |
| **Pillar Page** | `pillar_page` | Event | The parent page or pillar title for attribution. |
| **Pillar Type** | `pillar_type` | Event | E.g. “Education”, “Conversion”, “Support”, “Authority”. |
| **Post Type** | `post_type` | Event | WordPress post type (page, project, blog, etc.). |
| **Event Category** | `event_category` | Event | Mirrors the GA4 recommended category concept for clarity in reporting. |
| **Event Label** | `event_label` | Event | Adds contextual label (CTA name, section viewed, etc.). |
| **Service Type** | `service_type` | Event | For service-specific CTAs or forms. |
| **Meeting Type** | `meeting_type` | Event | Tracks meeting type (if defined via data attributes). |
| **Meeting Location** | `meeting_location` | Event | Tracks meeting location if relevant. |
| **Ad Tag Types** | `ad_tag_types` | Event | Pipe-separated list of ad networks detected on the page. |
| **Ad Tag Count** | `ad_tag_count` | Event | Number of ad tracking tags detected on page. |


---

## **💰 2\. Custom Metrics (Event Scope)**

| Name | Event Parameter | Scope | Description |
| :---- | :---- | :---- | :---- |
| **Event Value (AUD)** | `value` | Event | Tracks the numeric value for CTAs and conversions. |
| **Depth Percent** | `depth_percent` | Event | Scroll Depth Percentage (sum) → total of all values sent. |
| **Ad Tag Count (Metric)** | `ad_tag_count` | Event | Optional if you prefer to see total ad tag detections as a number. |

*(GA4 will ignore duplicate names between metric and dimension, so you can use both for numeric aggregation.)*

## **💰 Calculated metrics **

| Name | API name | Formula | Unit | Description |
| :---- | :---- | :---- | :---- |:---- |
| **Average Scroll Depth** | `calcMetric:average_scroll_depth` | {depth_percent} /{Event count} | Standard | Average of depth_percent per scroll event |


*(GA4 will ignore duplicate names between metric and dimension, so you can use both for numeric aggregation.)*


---

## **⚡ 3\. Optional Quality-of-Life Dimensions**

If you want more granular control later:

| Name | Event Parameter | Scope | Description |
| :---- | :---- | :---- | :---- |
| **Page Path** | `page_path` | Event | Helpful for DebugView and ad-tag alerts. |
| **Page Title (Custom)** | `page_title` | Event | Optional if you want to use your own rather than GA’s built-in one. |

---

## **🧠 4\. Recommended Event Parameters to Keep Default**

GA4 already auto-captures these, so you **don’t** need to add them as custom definitions:

* `page_location`  
* `page_title`  
* `page_referrer`  
* `session_id`  
* `engagement_time_msec`

Your script already sends a `page_view` event, so these will remain linked automatically.

---

## **✅ 5\. Implementation Tips**

* Keep all custom dimension names **consistent** with the event parameters (e.g. `pillar_page` \= `pillar_page`).  
* Each dimension name should be **lowercase with underscores** in GA4 to match your code.  
* You can test it in **Realtime → View event parameters → DebugView** to confirm they’re arriving.  
* After creating them, GA4 needs \~24 hours before data appears in standard reports, but **Explorations** can see them instantly if debug mode is active.
