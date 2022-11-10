The benefits recommendation widget provides a small set of recommended benefits and can be integrated into any site:


<img width="835" alt="Screen Shot 2022-09-28 at 4 37 56 PM" src="https://user-images.githubusercontent.com/353360/192906924-24f1c983-e71c-4087-a26c-86649af5b746.png">


## How to integrate the widget code into your site

There are two parts to the benefits recommendation widget:

- The custom element HTML tag
- The javascript

The custom element HTML should be placed wherever in your page you want the widget to appear. It will size itself appropriately and inherit your fonts and basic site styles.

The javascript is small and designed not to interfere with any page rendering activity. It will wait for all other page activity to complete then load and render itself.


## Integration

### Video demonstrating adding widget to a site

<a href="https://www.youtube.com/watch?v=9GI_PmDx27I"><img src="https://img.youtube.com/vi/9GI_PmDx27I/0.jpg"></a>

<a href="https://user-images.githubusercontent.com/353360/200969014-c003a0f4-814b-4d40-9f2c-b0e7e45cfe3c.mov">Download video directly</a>

### Integration instructions

We recommend integrating by placing the custom element and the script tag on your page:
	
	```
	<cagov-benefits-recs></cagov-benefits-recs>
	<script type="module" async defer src="https://d1c0zaf5iw40ns.cloudfront.net/index.js"></script>
	```

## Expected Behavior

- The script is called with type module so it will not be retrieved or executed by browsers who do not support ES6 like Internet Explorer. This prevents those visitors from incurring any bandwidth or code execution costs from this widget. When legacy browsers encounter this code it is ignored and no widget content will be displayed to page visitors.
- The client side script is lightweight and when integrated with the above script tag is told to defer loading until other assets have completed. This will prevent it from getting in the way of other page content rendering.
- The widget code is a web component using a shadow DOM so its javascript and CSS are encapsulated in their own class and DOM and will not affect content on the page outside the benefits recommendation widget.
- When the widget code executes it makes a call to retrieve the links to display from the benefits API.
- The ODI team controls the links to display on each site and we will adjust the links returned based on their effectiveness to drive traffic as well as the willingness of the partner sites to receive traffic.
- The API will only return links to State of California benefits programs.
- If the API does not respond the widget will not display anything at all. This is expected during some moments when we want to throttle traffic to all our linked destinations.
