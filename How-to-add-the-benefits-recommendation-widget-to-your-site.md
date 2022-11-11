The benefits recommendation widget provides links to a small set of recommended benefits. It can be integrated into any site:


<img width="835" alt="Screen Shot 2022-09-28 at 4 37 56 PM" src="https://user-images.githubusercontent.com/353360/192906924-24f1c983-e71c-4087-a26c-86649af5b746.png">


## How to add the widget to your site

There are two parts to the benefits recommendation widget:

- The custom element HTML tag
- The javascript

The custom element HTML should be placed wherever in your page you want the widget to appear. It will size itself appropriately and inherit your fonts and basic site styles.

The javascript is small and designed not to interfere with any page rendering activity. It will wait for all other page activity to complete then load and render itself.


## Integration

### Video demonstration

<a href="https://www.youtube.com/watch?v=9GI_PmDx27I"><img src="https://img.youtube.com/vi/9GI_PmDx27I/0.jpg"></a>

<a href="https://user-images.githubusercontent.com/353360/200969014-c003a0f4-814b-4d40-9f2c-b0e7e45cfe3c.mov">Download video directly</a>

### Integration instructions

We recommend integrating by placing the custom element and the script tag on your page:
	
	```
	<cagov-benefits-recs></cagov-benefits-recs>
	<script type="module" async defer src="https://benefits-recommendation.innovation.ca.gov/index.js"></script>
	```

## Domains used

The summary of domains used by the widget are:
1. https://benefits-recommendation.innovation.ca.gov
2. https://k61aw4mwkc.execute-api.us-west-1.amazonaws.com

The first domain is used to retrieve the javascript file: https://benefits-recommendation.innovation.ca.gov/index.js

Then the javascript client side code will retrieve the set of links with a GET request to: https://k61aw4mwkc.execute-api.us-west-1.amazonaws.com/benefits this is followed by some POST events recording user interactions like clicks on links which POST to: https://k61aw4mwkc.execute-api.us-west-1.amazonaws.com/event

## Expected behavior

- The script is called with type module so it will not be retrieved or executed by browsers who do not support ES6 like Internet Explorer. This prevents those visitors from incurring any bandwidth or code execution costs from this widget. When legacy browsers encounter this code it is ignored and no widget content will be displayed to page visitors.
- The client side script is lightweight and when integrated with the above script tag is told to defer loading until other assets have completed. This will prevent it from getting in the way of other page content rendering.
- The widget code is a web component using a shadow DOM so its javascript and CSS are encapsulated in their own class and DOM and will not affect content on the page outside the benefits recommendation widget.
- When the widget code executes it makes a call to retrieve the links to display from the benefits API.
- The ODI team controls the links to display on each site and we will adjust the links returned based on their effectiveness to drive traffic as well as the willingness of the partner sites to receive traffic.
- The API will only return links to State of California benefits programs.
- If the API does not respond, the widget will not display anything at all. This is expected during some moments when we want to throttle traffic to all our linked destinations.


## Safeguards

We test the widget by adding it to web page code to see how it works in different environments. So far we have added it to exported frontend code extracted from the following environments:
- ODI site
- CA housing site COVID-19 rent relief page
- EDD UI Claim status page

### Performance
- The size of the widget js code is 6k gzipped.

### Readability
- The text presented in the widget meets our 6th grade readability targets.

### Automated accessibility audit
- The widget is run through automated accessibility audits using axe.

### Testing with screen reader
- The widget has been reviewed using the VoiceOver screenreader.

### Testing with keyboard only
- All content in the widget is reachable with keyboard navigation shortcuts, and does not require a mouse to navigate.

### Testing at different screen sizes
- Widget content is designed responsively to take up the limited space provided and reformat in smaller widths.

### Failure modes
This widget is an presented on pages as a helpful additional activity but is not the main content on a page so it is designed to fail gracefully.
- In older browsers which do not support web components, nothing will display.
- In older browsers which do not support ES6, no code will be retrieved or executed and nothing will display.
- If JS errors occur or the API is unavailable, the widget will not display.
- If our linked benefits partners want us to limit traffic, some links may be removed so a smaller set will be displayed, or no links will be returned and the widget will not display anything to the user. There will be no visible container or space displacement at all.

### Addressing problems
We are available if an implementation partner requires specific behavior on their site. The widget can be quickly modified to meet new requirements.